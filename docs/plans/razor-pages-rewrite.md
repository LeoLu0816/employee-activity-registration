# 改寫為 Razor Pages 完整系統

## 目標

把專案從「Controllers API ＋ 之後接 Vue」改成**單一 ASP.NET Core Razor Pages 網站**，由 AI 寫完四個核心流程。學員的任務是**閱讀並看懂 Razor Pages**，之後做小修改練習。

- 欄位與業務邏輯維持最小：不加分頁、搜尋、管理後台、候補。
- 程式碼以「好讀」優先：每個 PageModel 短、註解說明 Razor 概念，不追求抽象。

## 已對齊的決定

| 題目 | 結論 |
|---|---|
| 既有 API | 整個換掉：刪 Controllers、Dtos、WeatherForecast、`.http`、API 整合測試、OpenApi 套件。Entity、DbContext、Migration、Options、日誌 Middleware 保留沿用 |
| 登入 | 選展示員工就登入：Cookie 驗證、無密碼、不用 Identity |
| 專案名稱 | `ActivityRegistration.Api` → `ActivityRegistration.Web`（資料夾、csproj、namespace、slnx、測試專案一起改） |
| 課綱 | 改成「Razor Pages 閱讀導覽」：更新 README、curriculum、learning-guide、progress、CLAUDE.md |

## 功能範圍

四個流程＋登入登出：

1. 活動列表：標題、分類、名額、剩餘名額。
2. 活動詳情：顯示資訊與自己的報名狀態；按鈕「報名」。
3. 我的報名：列出自己的報名（含已取消）；有效的可按「取消」。
4. 取消後可在詳情頁重新報名。
5. 登入頁：下拉選員工；導覽列顯示目前員工與登出按鈕。

業務規則（沿用 docs/README.md）：

- 同一員工同一活動只有一筆；取消改狀態，重新報名把同一筆改回 Active。
- 有效報名數不得超過名額：報名時在交易內（Serializable）計數再寫入，夠讀懂即可，不做壓測級設計。
- 只能取消自己的報名；重複取消不會出錯也不會重複釋放名額。

展示員工放 `appsettings.json` 的 `DemoEmployees`（Id、Name，2～3 人），不建資料表；EmployeeId 寫進 Claims，報名表沿用 `EmployeeId` 欄位。**資料庫結構不變，不需新 Migration。**

## 目標結構

```
src/ActivityRegistration.Web/
  Program.cs                      AddRazorPages、Cookie 驗證、資料夾授權、DbContext、服務註冊
  Options/ApplicationOptions.cs   沿用
  Options/DemoEmployeeOptions.cs  展示員工清單
  Data/AppDbContext.cs            沿用（只改 namespace）
  Entities/*                      沿用
  Migrations/*                    沿用（只改 namespace）
  Services/ActivityService.cs     列表／詳情（含剩餘名額、自己的報名狀態）
  Services/RegistrationService.cs 報名、取消、我的報名；回傳簡單結果 enum
  Pages/
    _ViewImports.cshtml  _ViewStart.cshtml
    Shared/_Layout.cshtml         導覽列、TempData 訊息
    Index.cshtml(.cs)             活動列表（首頁）
    Activities/Detail.cshtml(.cs) 詳情＋OnPostRegisterAsync
    Registrations/Mine.cshtml(.cs) 我的報名＋OnPostCancelAsync
    Account/Login.cshtml(.cs)     選員工登入
    Account/Logout.cshtml.cs      OnPost 登出
    Error.cshtml(.cs)
  wwwroot/css/site.css            少量手寫 CSS，不引入 Bootstrap／JS 套件
tests/ActivityRegistration.Web.Tests/
  WebFactory.cs                   由 ApiFactory 改名，邏輯不變
  PagesTests.cs                   頁面整合測試
```

## 刻意示範的 Razor Pages 概念（閱讀重點）

| 概念 | 出現在哪 |
|---|---|
| `@page` 與路由範本（`@page "{id:int}"`） | Detail |
| PageModel、`OnGetAsync`／`OnPostAsync` | 全部頁面 |
| 具名 handler（`asp-page-handler="Register"` → `OnPostRegisterAsync`） | Detail、Mine |
| `[BindProperty]`、Model Binding、`ModelState` 驗證 | Login |
| Tag Helpers：`asp-page`、`asp-route-id`、`asp-for`、`asp-items` | 全部 |
| 自動 Anti-forgery（表單自帶 token） | 所有 POST |
| PRG：POST 後 `RedirectToPage`＋`TempData` 訊息 | Detail、Mine |
| Layout、`ViewData["Title"]`、`_ViewImports` | Shared |
| `[Authorize]` 與 `AuthorizeFolder` 慣例、未登入導向登入頁 | Program.cs |
| Cookie 驗證、Claims、`User.FindFirstValue` | Login、Services 呼叫端 |
| 回傳 `NotFound()`／`Page()` | Detail |

每個 `.cshtml.cs` 開頭用繁中註解說明「這頁示範什麼」。

## 測試

`PagesTests.cs`（真實 SQL Server，沿用測試庫重建機制）：

1. 首頁 200，含三個種子活動標題。
2. 未登入進「我的報名」→ 302 導向 `/Account/Login`。
3. 登入 → 報名活動 → 我的報名出現該活動。
4. 重複報名 → 顯示「已報名」訊息，資料仍一筆。
5. 取消 → 狀態變已取消；再取消不出錯；重新報名成功。
6. 名額滿（測試內把某活動名額設小）→ 報名失敗訊息。
7. 不存在的活動詳情 → 404。

POST 需 anti-forgery：測試先 GET 頁面取出 `__RequestVerificationToken` 與 Cookie 再送出；寫一個小 helper。

## 執行步驟

1. **改名與清理**（AI 自己做，機械活）：`git mv` 專案與測試資料夾、改 csproj／slnx／namespace；刪除既有 API 檔案與測試；`dotnet build` 綠燈。刪除清單：
   - `Controllers/ActivitiesController.cs`、`Controllers/WeatherForecastController.cs`
   - `Dtos/ActivitySummaryDto.cs`、`WeatherForecast.cs`、`ActivityRegistration.Api.http`
   - `tests/.../ActivitiesApiTests.cs`
   - csproj 的 `Microsoft.AspNetCore.OpenApi` 參考
2. **先寫測試**（派 agy，不行改 codex；第一次 session）：只寫 `PagesTests.cs`＋helper，AI 實跑確認紅燈。
3. **寫實作**（派另一次 session，看不到上一次）：Program.cs、Services、Pages、CSS；不准改測試。AI 跑 `dotnet test` 綠燈並看 diff。
4. **畫面驗證**：AI 用 claude-in-chrome 開 `http://localhost:5152` 走完登入→報名→取消→重新報名→名額滿，截圖放 `screenshots/`。
5. **文件**：
   - `docs/README.md`：技術方向改 Razor Pages、移除 API 表與 Vue。
   - `docs/curriculum.md`：改成 Razor Pages 閱讀導覽（建議閱讀順序＋每站問題＋小修改練習）。
   - `docs/learning-guide.md`：分工改成「AI 寫、學員讀與改」。
   - `docs/progress.md`：checkpoint 改到閱讀導覽第一站。
   - `CLAUDE.md`：路徑與指令改 `.Web`，移除 `.http` 說明。
6. **完工**：寫 `archive/reports/razor-pages-rewrite.report.md`、本檔 `git mv` 成 `archive/razor-pages-rewrite.done.md`、更新 `docs/plans/README.md`；commit／push。

## 驗收

- `dotnet build` 0 警告 0 錯誤；`dotnet test` 全綠。
- 瀏覽器走完四個流程，兩個員工切換後各看各的報名。
- `git grep -n "ActivityRegistration.Api"` 只剩 git 歷史以外 0 筆。
- `git diff --check` 通過。

## 不做

Identity／密碼、管理後台、分頁搜尋、Redis、Azure、壓測、前端框架與 JS 套件。原 C04～C12 的進階主題在閱讀導覽完成後另行討論。
