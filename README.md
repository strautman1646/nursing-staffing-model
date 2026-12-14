# Nursing Staffing Model

A static, browser-based calculator for nursing leaders exploring how HPPD, patient volume, shift staffing, ratios, and FTE assumptions relate. The first version supports two workflows:

1. **Start with HPPD:** estimate average census, whole-number day/night staffing, average census per assigned RN, and productive/straight/budgeted FTEs.
2. **Start with beds and ratios:** enter care groups with their own beds, patient days, and day/night ratios; calculate average census, whole-number staffing by group, implied HPPD, and FTEs.

## Assumptions and formulas

- Average daily census = patient days in the period ÷ days in the period.
- HPPD staffing hours per day = target HPPD × average daily census.
- In the ratio model, RNs are calculated for each care group and shift as `ceil(group average census ÷ patients-per-RN ratio)`.
- Implied HPPD = daily RN hours ÷ total average daily census. The charge-RN setting controls whether charge RN hours are included in the displayed HPPD.
- Productive FTEs = annual direct RN hours ÷ paid hours per straight FTE.
- Budgeted FTEs = productive FTEs ÷ productive-time factor. Turn off the adjustment to show straight FTEs without an allowance for PTO or other non-worked paid time.
- FTE calculations annualize average census over the editable days-per-year setting, default 365.

The ratio workflow rounds staffing at average census. It does not replace daily staffing grids, account for patient turnover, or determine a safe staffing ratio. Users should enter assumptions consistent with their local policies, applicable regulations, and finance definitions. In particular, decide whether the HPPD value being modeled includes charge RN hours.

## Run locally

Open `index.html` in a current browser. It has no build step, server, external dependency, login, or database. Values are calculated in the browser and are not transmitted or saved.

## Publish with GitHub Pages

1. Create a GitHub repository for this project and add `index.html` and `README.md` at the repository root.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the default branch and `/ (root)`, then save.
4. GitHub will provide a public `https://<account>.github.io/<repository>/` address after the deployment finishes.

The current workspace did not have a connected GitHub repository when this starter project was created, so these files are ready to review before being pushed to a repository.
