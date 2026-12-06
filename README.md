### Notes from a day with FaceOnLive

I wire identity checks into onboarding flows. Most days that means FaceOnLive: a selfie and an ID document go in, a verdict comes out.

| What runs on its own | Where I still look twice |
|---|---|
| Passports, national IDs, driver licences and residence permits | Very old documents |
| Liveness check that rejects a photo of a photo or a screen replay | Glare and cropped document photos |
| Face match between the selfie and the document portrait | Poor lighting |
| AML, PEP and sanctions screening during signup | Identical twins |

The left side is the part I can leave alone. The right side is why manual review stays in the loop, and I don't plan to remove it.

I call it through the API from web code and use the SDK in mobile apps. Most of my work is onboarding for fintech and marketplaces, with the occasional gaming or HR project.

One habit: when a check fails, I read the reason before I blame the user. Usually the photo was poor, and a retake fixes it.

FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=HILUKS)