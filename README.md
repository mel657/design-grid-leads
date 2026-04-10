# Leads

Prospect and client tracking for Design Grid outreach.

## Structure

- `index.md` — master list of all prospects with status
- `prospects/architects/` — individual files per architect prospect
- `prospects/finance/` — individual files per finance prospect
- `prospects/building-surveyors/` — individual files per building surveyor prospect
- `clients/` — converted leads with project notes

## Workflow

### Adding new prospects
1. Search for businesses by industry + suburb
2. **Verify still in business** before adding — search `"[Business Name]" [suburb] [industry]` and confirm active website, directory listing, or social media presence. If nothing current is found, do not add.
3. **Check website exists and is live** — 404 or no website is still a valid lead (note it), but a business with zero online presence and no search results should be ruled out.
4. Add confirmed prospects to `index.md` with website URL and heat rating
5. **Assess web presence** — fetch the website and note: copyright year, last updated, design quality, SEO issues
6. Assign heat rating (🔥 hot / ⚠️ warm / ✅ maintained / ❓ unknown)

### Outreach
7. Select template from `outreach-templates.md` based on heat and primary pain point
8. Personalise with specific observations from the website check
9. Send and update status in `index.md`
10. Follow up after 7–10 days if no response

### Ongoing
- Move status to `contacted` → `follow-up` → `qualified` → `client` as leads progress
- Move converted leads to `clients/` folder
- Mark dead leads as `not a fit`
