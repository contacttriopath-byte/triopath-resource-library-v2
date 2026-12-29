# Triopath Careers – Resource Library V2

Developer integration package for the live Triopath Careers Resources page. All 50 new PDF resources were published through Super Admin. The frontend enhancements in this repository have **not yet been deployed**.

## Included
- 50 actual book covers rendered from the original PDF first pages
- Book detail profiles, substantive descriptions, learning outcomes, audience, level and page counts
- Seven category filters, search, preview and download
- Existing published resources/API retained as the source of truth

## Integration
1. Review [INTEGRATION_GUIDE.txt](INTEGRATION_GUIDE.txt).
2. Download [Triopath_Resource_Library_V2.zip](Triopath_Resource_Library_V2.zip) for the complete package, including updated source files and cover assets.
3. On an up-to-date branch of the actual frontend repository, verify the [patch](Triopath_Resource_Library_V2.patch):

```bash
git apply --check Triopath_Resource_Library_V2.patch
git apply Triopath_Resource_Library_V2.patch
npm run typecheck
npm test -- --runInBand features/resources
npm run build
```

Reconcile conflicts with the deployed branch rather than overwriting developer changes. Deploy through the existing authorized pipeline after review. Verify category counts, real covers, profiles, search, preview/download and mobile layout at https://triopathcareers.com/resources.

## Verification status
The metadata logic was tested for the 50 entries and the patch applied to the supplied frontend snapshot. Full React/Jest and Next.js build validation is still required against the actual frontend repository.
