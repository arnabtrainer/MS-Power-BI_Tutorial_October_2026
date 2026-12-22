# Power BI Service | Hands-on guide

**Your goal** is to publish a report, save a useful view, build a dashboard and confirm that new source data reaches the report.

## 📂 Before you begin

- Sign in to [Power BI Service](https://app.powerbi.com/) with your work or school account. Use the same account in Power BI Desktop.
- Use a practice copy of any **Import-mode PBIX** with a slicer, a numeric card and a chart. For the refresh exercise, use a source you can safely edit.
- With **view-only access**, open an existing report and start at Step 3. Publishing, sharing, refresh settings and some advanced features depend on your permissions, licence and workspace capacity. Check the **…** menu if a command is hidden.

## 1. 🧭 Find your workspace

1. Open **Home** to find recent items. Use **Search** to locate a report by name.
2. Open **My workspace** for personal practice. Use **Workspaces** to find an authorised team workspace.
3. Choose your destination. For the app and role exercises, use a team practice workspace where you have the required access.

## 2. 📤 Publish from Desktop

1. In Power BI Desktop, save the practice file with a unique name.
2. Select **Home → Publish**, choose the destination and confirm. If prompted to replace someone else’s work, cancel and rename your file.
3. Return to the workspace in your browser. Locate the **Report** and **Semantic model** with the same name.

**Check** · Open the report to see visuals. Open the semantic model to find data connections and refresh settings. In **Lineage view**, trace the link between them.

## 3. 🔍 Explore the report

1. Open the report in **Viewing** mode. Use **Pages** to switch pages if available.
2. Note the card value. Select one slicer item, then select a chart bar. Observe which visuals change.
3. Expand **Filters** and inspect the applied filters. Clear the bar selection by clicking it again.
4. Hover over the chart and choose **Focus mode**. If it has a hierarchy, use **Drill down** to explore a category, then **Drill up**.
5. Return to the report and select **Reset to default**. Confirm the original value returns.

## 4. 🔖 Save a personal view and discuss it

1. Select a category. Open **Bookmarks → Personal bookmarks → Add** and name the view *My review*.
2. Change the selection, then reopen *My review*. Check that the saved selection returns.
3. Open **Comments**. Draft a question about the selected value. Post only in an authorised practice report.
4. Reset the report before pinning visuals.

## 5. 📊 Build a dashboard

1. Hover over a supported card or chart and select the **Pin** icon.
2. Choose **New dashboard**, enter *My KPI Overview* and select **Pin**.
3. Pin a second visual to the **existing** dashboard. Open the dashboard, then move and resize the tiles.
4. Select a tile to open its source report. Use the report for detailed filtering.

**Check** · You now have a single-page dashboard with two tiles. If Pin is unavailable, check your editing rights and try a standard chart.

## 6. 🔄 Refresh data and automate updates

### Connect the source

1. In the workspace, open the **semantic model → Settings**. Review **Gateway and cloud connections** and **Data source credentials**.
2. For a local Excel file or an on-premises source, map an available gateway connection that can reach the source. For a supported cloud source, confirm the cloud connection and sign-in. A locally synced file path still counts as a local path.

### Prove that refresh works

1. Record an unfiltered total. In your practice source, increase one included numeric value by 10 and save. Use a card that sums that column.
2. On the semantic model, choose **Refresh → Refresh now**.
3. Open **Refresh → Refresh history**. After a successful run, reopen the report or refresh its visuals. The total should increase by 10.
4. Restore the original value and repeat the refresh to return to the starting total.

**Why this matters** · Refreshing report visuals reads the current model. Refreshing an Import semantic model retrieves updated source data.

### Schedule the refresh

1. Open **Semantic model → Refresh → Schedule refresh**. Enable the schedule.
2. Choose the frequency, time zone and refresh slot. Review failure notifications and select **Apply**.
3. Check the saved schedule. If the refresh fails, open the error details and verify credentials, source location and gateway availability.

## 7. 🔐 Share and test access

1. Open **Share** on the report. Review the recipients and permissions. Send only to authorised users. Use **Manage permissions** to review access.
2. In a team workspace, open **Manage access**. Compare **Viewer** access with **Contributor**, **Member** and **Admin** permissions.
3. If the model has a row-level security (RLS) role, open **Semantic model → … → Security**. Choose **… → Test as role** beside the role. Compare the visible rows and totals with the unrestricted view, then exit the test.

**Check** · A slicer changes the view. RLS restricts data access for workspace Viewers. Workspace Admins, Members and Contributors are outside that restriction.

## 8. 📬 Distribute and monitor reports

| Feature | Try it if available |
|---|---|
| App | In a team workspace, select **Create app**. Choose content and review each audience. Preview before publishing. |
| Subscription | Open the report, select **Subscribe** and create a subscription for yourself. Review the page and delivery options. |
| Alert | Open **Alerts**, select a supported measure and define a threshold. Check who will receive the notification before activating it. |

A subscription follows a schedule. An alert responds to a condition. Report alerts may require Fabric Activator access.

## 9. 💡 Explore Insights and Copilot

1. Open **Insights** if available. Compare a suggested pattern with the chart and its active filters.
2. Open **Copilot** and ask, “Summarise this page and identify the largest change. Which visual supports your conclusion?”
3. Verify the figures against the report before sharing the summary.

## ✅ Final check

- [ ] I can locate a report and its semantic model.
- [ ] I can restore a bookmark and reset the report.
- [ ] I can open a source report from a dashboard tile.
- [ ] I can explain how to refresh imported data and check refresh history.
- [ ] I can distinguish sharing, row-level security, subscriptions and alerts.

## 🟤 YouTube Video Tutorial Link
* https://www.youtube.com/watch?v=EGNUfv-J_co&list=PL6Omre3duO-Oy8WsplPPwImWWy428RwoX

**Microsoft Learn** · [Service basics](https://learn.microsoft.com/en-us/power-bi/fundamentals/service-get-started) · [Scheduled refresh](https://learn.microsoft.com/en-us/power-bi/connect-data/refresh-scheduled-refresh) · [Row-level security](https://learn.microsoft.com/en-us/power-bi/enterprise/service-admin-rls) · [Report alerts](https://learn.microsoft.com/en-us/power-bi/explore-reports/business-user-set-alerts)
