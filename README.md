<p align="center">
  <img src="public/logo.jpg" alt="yonah-page-health" width="280"/>
</p>

# yonah-page-health

React + Vite single-page application for **Yonah-Health**: an autonomous AI agent for clinical decision support with verifiable per-decision provenance, serving clinicians and patients under EU AI Act + EU MDR + GDPR + FDA SaMD + HIPAA + MHRA SaMD + NHS DTAC + CFM 2.314 + ANVISA RDC 657 + LGPD.

## Relationship to the framework

This repository is the **health** instantiation of the **Yonah AI** family.

It is derived from the framework repository [**yonah-page**](https://github.com/yonah-ai/yonah-page) (Apache-2.0), which is the upstream source of the framework-agnostic React + Vite + react-flow + zustand scaffolding, the Vercel deployment configuration, the WebSocket pipeline-view component, the envelope-node component, the validator-badge component, the API key input, the dashboard / chat / pipeline / result / account pages, the Navbar + Footer chrome, and the Yonah palette tokens.

This repository overrides only files inside the framework's documented override surface. Everything else inherits from upstream and updates via:

```bash
git fetch upstream
git merge upstream/main
```

If a non-override file conflicts during the merge, the framework has changed something this vertical depends on — read the framework's changelog before merging.

## Health-specific overrides

- **Brand assets**: `public/logo.jpg`, `src/assets/logo.jpg`, `public/favicon.ico`, `.github/social-preview.jpg` — health-vertical logo from the Yonah brand assets.
- **Vertical hero copy**: clinician-and-patient register; clinical-protocol-as-shared-contract framing; per-decision-provenance-after-commit messaging; v1-clinician-led posture with v2-patient-formative deferred.
- **Vertical copy** (EN / PT / ES): clinical strings — `protocol`, `clinician`, `patient`, `case`, `diagnosis`, `referral`, `care plan` — bound to the framework's audience-agnostic UI primitives.
- **Regulatory badges**: EU AI Act + EU MDR Rule 11 + GDPR Article 9 + FDA SaMD + Cures Act Section 3060 + HIPAA + MHRA SaMD + NHS DTAC + CFM 2.314 + ANVISA RDC 657 + LGPD Articles 11 / 20 — rendered in the per-jurisdiction landing-page chip rows.
- **Theme**: re-exports the framework's Yonah palette unchanged (Imperial Green `#004B3C` + Marble White `#FAF9F6` + Deep Slate `#1F2933` + Steel Silver `#BCC6CC` + Mist Sage `#D6E2DA`); no vertical-specific tint at this stage.

## Companion paper

The health vertical is being prepared for submission to **Artificial Intelligence in Medicine** (Elsevier). See the paper's Section 5 (Prototype) for the deployment topology this frontend implementation supports: a HIPAA-eligible AWS region for the US deployment, an `eu-central-1` Frankfurt region for the EU deployment under the Notified Body conformity-assessment hook, and a São Paulo `sa-east-1` region for the Brazilian deployment with LGPD-compliant data residency.

## Status

**Early derive.** This repository has just been forked from the framework upstream and the vertical override layer has been applied at the identity-and-brand level (logo, favicon, README). Concrete vertical components (`ArtefactEditor` specialised to clinical-protocol authoring; `VerticalHero` for the clinical landing page; jurisdictional badge rows; clinical copy bindings) are TODO and will be implemented before the paper's prototype-section deadline. The framework's audience-agnostic UI primitives are inherited unchanged from upstream.

## License

Apache-2.0. Same as the framework. See [LICENSE](LICENSE).

## Sibling repositories

- **Framework upstream (must inherit from)**: [yonah-page](https://github.com/yonah-ai/yonah-page), [yonah-agent](https://github.com/yonah-ai/yonah-agent).
- **Backend pair** (same vertical): [yonah-agent-health](https://github.com/yonah-ai/yonah-agent-health).
- **Other verticals**: [yonah-page-edu](https://github.com/yonah-ai/yonah-page-edu) + [yonah-agent-edu](https://github.com/yonah-ai/yonah-agent-edu); [yonah-page-hire](https://github.com/yonah-ai/yonah-page-hire) + [yonah-agent-hire](https://github.com/yonah-ai/yonah-agent-hire) — both forthcoming.
- **Frozen historical** (do not depend on): [yonah-edu-page](https://github.com/yonah-ai/yonah-edu-page), [yonah-edu-agent](https://github.com/yonah-ai/yonah-edu-agent).
- **Org profile**: [yonah-ai/.github](https://github.com/yonah-ai/.github).
