# Tableau Next Dashboard in a Custom Tab (Life Sciences Commercial)

How to show a **Tableau Next dashboard** in the **Life Sciences Commercial** app, on desktop and on the LSC iPad app, by putting it on a **Lightning App Page** and exposing that page as a **custom Lightning Page tab**.

The example tab in this guide is **`LSC_Custom_TabNext_Dashboard`**.

---

## How it is configured

This is how you configure a Tableau Next dashboard for Life Sciences Commercial users. Drag the standard **Tableau Next Dashboard** Lightning component onto an App Page, then add that page to the app as a tab. The dashboard renders on desktop and in the LSC iPad app, with interactive filters.

```
Life Sciences Commercial app (lsc4ce__lifeSciencesCommercial)
  └── Navigation item: LSC_Custom_TabNext_Dashboard      (CustomTab, Lightning Page tab)
        └── Lightning Page: LSC_Custom_TabNext_Dashboard (FlexiPage, App Page, One Region)
              └── Component: Tableau Next Dashboard      (analytics_embedding:dashboard)
                    └── Dashboard: LSC Visit Analytics   (API name New_Dashboard)
```

---

## ⚠️ Important notes

> [!IMPORTANT]
> **Don't use Admin Console → Mobile → UI Settings to add a Tableau Next dashboard.**
> That Admin Console tile is only for adding **Tableau Followed Metrics**. Dashboards are added differently: put the dashboard on a Lightning App Page and add that page to the app as a tab, as described below.

> [!IMPORTANT]
> **Tableau Next is not the same as Tableau.**
> In Lightning App Builder, drag the **Tableau Next Dashboard** component onto the FlexiPage. **Don't** use the Tableau Dashboard component or any other plain *Tableau* component, such as *Tableau View*. Those components embed classic Tableau (Tableau Server / Tableau Cloud) content and won't display a Tableau Next dashboard.

---

## Result

**LSC iPad app.** The `LSC_Custom_TabNext_Dashboard` tab renders the dashboard:

![Mobile - custom tab](images/07_mobile_custom_tab_dashboard.png)

Dashboard filters (for example *Account Name*) work on mobile:

![Mobile - filter](images/08_mobile_custom_tab_filter.png)

**Desktop (Lightning Experience).** The same tab in the Life Sciences Commercial app:

![Desktop - custom tab](images/09_desktop_custom_tab.png)

---

## Prerequisites

- Tableau Next (Data Cloud / Analytics) is enabled, and a **published Tableau Next dashboard** exists. This guide uses *LSC Visit Analytics* (`New_Dashboard`).
- Users have the Tableau Next permissions needed to view the dashboard and its underlying semantic model and data.
- Admin access to Setup / Lightning App Builder.

---

## Step-by-step setup (online, in Setup)

### Step 1: Create the Lightning App Page

1. **Setup → Lightning App Builder → New**.
2. Choose **App Page**, name it `LSC_Custom_TabNext_Dashboard`, and pick the **One Region** template.
3. In the **Components** panel, search for `Tableau`. Drag **Tableau Next Dashboard** (under *Standard*) onto the canvas.
   > Pick **Tableau Next Dashboard** exactly. Don't pick the Tableau Dashboard component, *Tableau View*, or the other non-Next Tableau components in the list.
4. Configure the component properties:

   | Property | Value used here |
   |---|---|
   | Dashboard | `LSC Visit Analytics` |
   | Height (px) | `1000` |
   | Hide Dashboard Header | unchecked |
   | Hide Actions | unchecked |
   | Open Dashboard | `Inline` |

5. **Save**.

![App Builder - Tableau Next Dashboard component](images/06_app_builder_tableau_next_component.png)

### Step 2: Create the Lightning Page tab

When you click **Activation...** in App Builder, or go to **Setup → Tabs → Lightning Page Tabs → New**, create a tab for the page:

- Lightning Page: `LSC_Custom_TabNext_Dashboard`
- Tab Label / Name: `LSC_Custom_TabNext_Dashboard`
- Tab Style: any (this example uses *PDA*)

![Custom tab detail](images/03_custom_tab_detail.png)

### Step 3: Add the tab to the Life Sciences Commercial app

1. **Setup → App Manager**. Find **Life Sciences Commercial** (`lifeSciencesCommercial`, Lightning (Managed)).

   ![App Manager - Life Sciences Commercial](images/01_app_manager_life_sciences_commercial.png)

2. From the row's ▼ menu, click **Edit**. This opens the app in Lightning App Builder.
3. Go to **Navigation Items**. Move **LSC_Custom_TabNext_Dashboard** from *Available Items* to *Selected Items*.
4. **Save**.

   ![App navigation items](images/02_app_navigation_items.png)

   > Because Life Sciences Commercial is a managed app, the tab is stored as a **subscriber tab**. Retrieved metadata shows `<subscriberTabs>LSC_Custom_TabNext_Dashboard</subscriberTabs>`.

5. Make sure the tab is visible (*Default On*) for the relevant profiles or permission sets.

### Step 4: Refresh the mobile app

Make the LSC iPad app pick up the new navigation item: log out and back in, or refresh metadata, or regenerate the mobile metadata cache if your org uses one. The tab then appears in the top navigation bar.

---

## Revisiting or editing the page later

To find and edit the page later:

1. **Setup → Lightning App Builder**. Open **LSC_Custom_TabNext_Dashboard** in the Lightning Pages list.

   ![Lightning Page detail](images/04_lightning_page_detail.png)

2. Click **Edit** to open the page in Lightning App Builder:

   ![App Builder - edit page](images/05_app_builder_edit.png)

3. Click the dashboard on the canvas to see the **Tableau Next Dashboard** component properties on the right (see Step 1's screenshot).

> *Assignments By App* shows "No Assignments to display". That is expected: the page is reached through its **tab**, not set as an app home page.

---

## Deploy with the Salesforce CLI (alternative)

This repo contains the page and the tab as source (API **68.0**):

```
force-app/main/default/
├── flexipages/LSC_Custom_TabNext_Dashboard.flexipage-meta.xml
└── tabs/LSC_Custom_TabNext_Dashboard.tab-meta.xml
manifest/package.xml
```

```bash
sf project deploy start -o <your-org> -x manifest/package.xml
```

Before deploying, change the `dashboardId` value in the FlexiPage to the **API name of a Tableau Next dashboard in your org**:

```xml
<componentInstance>
    <componentInstanceProperties>
        <name>dashboardId</name>
        <value>New_Dashboard</value>   <!-- Tableau Next dashboard API name -->
    </componentInstanceProperties>
    <componentInstanceProperties><name>height</name><value>1000</value></componentInstanceProperties>
    <componentInstanceProperties><name>hideActions</name><value>false</value></componentInstanceProperties>
    <componentInstanceProperties><name>hideTitle</name><value>false</value></componentInstanceProperties>
    <componentInstanceProperties><name>navigationMode</name><value>Inline</value></componentInstanceProperties>
    <componentName>analytics_embedding:dashboard</componentName>
</componentInstance>
```

After deploying, do **Step 3** in the UI to add the tab to the Life Sciences Commercial app. The app is managed (`lsc4ce`), so this repo doesn't deploy the app itself.

---

## Troubleshooting

| Symptom | Check |
|---|---|
| Tab missing in the app | It isn't in the app's Navigation Items, or tab visibility is Hidden for the user's profile. |
| Component is blank or shows an error | The user lacks Tableau Next / dashboard access, or `dashboardId` doesn't exist in the org. |
| Dashboard is cut off | Increase the **Height (px)** property. |
