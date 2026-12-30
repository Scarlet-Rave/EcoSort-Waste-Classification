# EcoSort

**EcoSort identifies the material of a waste item from a photo and provides sorting guidance.**

### [Open the live website](https://scarlet-rave.github.io/EcoSort-Waste-Classification/)

No installation is required, and your photo stays on your device.

EcoSort classifies each photo into one of six categories: **Cardboard, glass, metal, paper, plastic or trash**. It then provides clear guidance on how to sort the item. The project was developed as a university group project on machine learning.

## Screenshots

The first screenshot uses a sample image.

![EcoSort result for a sample cardboard box](docs/screenshots/result.png)

![The EcoSort sorting guide](docs/screenshots/sorting-guide.png)

## How to use it

1. Open the website.
2. Upload a JPEG or PNG photo (maximum 10 MB).
3. View the suggested material and the sorting guidance.

If the result is uncertain, EcoSort asks you to check the item yourself.

## Important notes

- For the best result, use a **clear, bright photo that shows one item**.
- The result may be incorrect, even when the confidence score is high.
- Recycling rules differ between locations. Please follow your local rules.
- The first classification downloads about 24 MB, so it may take longer.

## Project structure

| Section | File Location |
| --- | --- |
| Pages and text | `pages-ui/src/App.tsx` |
| Colours and layout | `pages-ui/src/index.css` |
| Sorting guidance | `pages-ui/public/catalog.json` |
| Photo preparation and classification | `pages-ui/src/preprocess.ts` and `pages-ui/src/inference.worker.ts` |
| Trained AI model | `pages-ui/public/models/` |
| Tests | `pages-ui/tests/` |
| Website publishing | `.github/workflows/pages.yml` |

The code used to train the model is not included in this repository.

## Run the project locally

**Requirements:** Node.js 24 and pnpm 11.

```bash
git clone https://github.com/Scarlet-Rave/EcoSort-Waste-Classification.git
cd EcoSort-Waste-Classification/pages-ui
pnpm install --frozen-lockfile
pnpm dev
```

Then open http://127.0.0.1:5174 in your browser. Run `pnpm test` to test your changes.

Any change to `pages-ui/` on the `main` branch updates the live website automatically.

## Further documentation

- [How the application works](pages-ui/README.md)
- [How the website is published](docs/GITHUB_PAGES.md)
- [How the model was verified](docs/STAGE_5C_VERIFICATION.md)
- [Credits and licenses](pages-ui/THIRD_PARTY_NOTICES.md)

**Built with:** React, TypeScript, Tailwind CSS, MobileNetV2 and ONNX Runtime Web. The model was trained on the [TrashNet](https://github.com/garythung/trashnet) dataset.
