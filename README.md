# Awesome AI Fashion Photography

> A curated list of AI tools, models, datasets and guides for fashion product photos, on-model photos and virtual try-on.

This list is for fashion shops and e-commerce teams who need catalogue and social images they can actually use. It focuses on practical tools and checks, not research papers; for papers, see [awesome-virtual-try-on](https://github.com/minar09/awesome-virtual-try-on). Every entry was opened and checked by hand, and is described in one plain sentence.

**Tiếng Việt:** Đây là danh sách chọn lọc các công cụ AI, mô hình, bộ dữ liệu và hướng dẫn cho ảnh sản phẩm thời trang, ảnh người mẫu và thử đồ ảo (virtual try-on). Danh sách viết cho shop thời trang và đội ngũ thương mại điện tử cần ảnh dùng được ngay, không thiên về nghiên cứu. Cần bài báo khoa học thì xem [awesome-virtual-try-on](https://github.com/minar09/awesome-virtual-try-on). Mỗi mục đều được mở và kiểm tra thủ công, mô tả bằng một câu ngắn.

## Contents

- [Hosted tools by job](#hosted-tools-by-job)
  - [On-model photos from product photos](#on-model-photos-from-product-photos)
  - [Virtual try-on](#virtual-try-on)
  - [Background change](#background-change)
  - [Packshot and ghost mannequin](#packshot-and-ghost-mannequin)
  - [AI fashion video](#ai-fashion-video)
  - [Upscaling](#upscaling)
- [General image models](#general-image-models)
- [Open-source projects and models](#open-source-projects-and-models)
  - [Virtual try-on models](#virtual-try-on-models)
  - [Video try-on](#video-try-on)
  - [Building blocks](#building-blocks)
  - [Open-weight generation models](#open-weight-generation-models)
- [Datasets](#datasets)
- [Practical guides](#practical-guides)
  - [Check an AI fashion photo before posting](#check-an-ai-fashion-photo-before-posting)
  - [Labelling AI images](#labelling-ai-images)
  - [Rights and licences](#rights-and-licences)
- [Related lists](#related-lists)
- [Disclosure](#disclosure)
- [Contributing](#contributing)
- [License](#license)

## Hosted tools by job

Web apps and APIs, grouped by the job a shop needs done. A tool appears under more than one job only when it has a separate official page for that job.

### On-model photos from product photos

- [Botika](https://botika.com) - Turns flat lay, hanger or ghost mannequin photos into on-model product images, using a library of AI models.
- [Caimera](https://www.caimera.ai) - Fashion visual platform that turns flat lays and other 2D inputs into on-model catalogue images and studio packshots.
- [Claid](https://claid.ai/fashion) - Generates on-model photos, lifestyle images and video from a flat lay or ghost mannequin shot.
- [Emage AI](https://emageai.studio) - Turns flat lay or mannequin product photos into on-model photos, with try-on, pose, background, makeup and hair, packshot and upscaling tools (Vietnamese interface).
- [FASHN](https://fashn.ai/product-to-model) - Turns flat lay, ghost mannequin or hanger photos into on-model images through a chat-style agent.
- [Gorda Digital Lab](https://gordadigitallab.com/on-model-photos-without-a-photoshoot/) - Studio that makes on-model images from flat lay, hanger or phone photos as a managed service, with a person checking each image against the garment.
- [Modelia](https://modelia.ai/flatlay-to-model) - Generates on-model images from flat lay apparel photos, with pose-change and image-to-video tools.
- [Photoroom](https://www.photoroom.com/tools/virtual-model) - Shows uploaded products on AI-generated fashion models and lets you save custom models for reuse.
- [Pixelz](https://www.pixelz.com/ai-models/) - Retouching company that produces AI fashion model images with human post-production as a managed service.
- [Rawshot](https://rawshot.ai) - Studio for shooting a collection on synthetic models, with controls for pose, light, background and framing.
- [Uwear](https://uwear.ai) - Turns supplier product photos into on-model catalogue photos and videos, including outfit combinations.

### Virtual try-on

- [AIUTA](https://www.aiuta.com) - Virtual try-on for shoppers, plus AI on-model and flat lay imagery that its team reviews before delivery.
- [FASHN](https://fashn.ai/virtual-try-on) - Puts clothing, shoes or accessories onto a model or shopper photo, in the web app or through an API.
- [Kolors Virtual Try-On](https://huggingface.co/spaces/Kwai-Kolors/Kolors-Virtual-Try-On) - Public Hugging Face demo of the try-on model from the Kolors team at Kuaishou.
- [WeShop AI](https://www.weshop.ai/apps/virtualtryon) - Applies an uploaded garment image onto AI models for website and marketing images.

### Background change

- [Clipdrop](https://clipdrop.co/replace-background) - Replaces the background behind a subject with a generated scene; Clipdrop is now part of Jasper.
- [Pebblely](https://pebblely.com) - Generates new backgrounds for product photos from templates, including in bulk.
- [Photoroom](https://www.photoroom.com/tools/background-remover) - Removes backgrounds and adds AI shadows and generated scenes for listing images.
- [Pixelcut](https://www.pixelcut.ai/background-remover) - Removes backgrounds from images and video, with batch editing and an API.

### Packshot and ghost mannequin

- [Dreamina](https://dreamina.capcut.com/ai-image/ai-ghost-mannequin) - CapCut's AI tool that turns flat lay, mannequin or model photos into ghost mannequin images.
- [Fotor](https://www.fotor.com/ai-image-generator/ghost-mannequin/) - Online tool that adds a 3D ghost mannequin effect to clothing photos.
- [Photoroom](https://www.photoroom.com/tools/ghost-mannequin) - Turns flat lay, hanger, mannequin or model photos into invisible-mannequin images, also in batch and in its Shopify app.

### AI fashion video

- [FASHN](https://fashn.ai/ai-fashion-videos) - Turns on-model or product photos into short fashion videos from a text description.
- [Google Veo](https://deepmind.google/models/veo/) - Google DeepMind's video generation model with native audio, available in Gemini, Flow and the Gemini API.
- [Kling AI](https://kling.ai) - Video and image generator with a canvas for storyboards and e-commerce assets.
- [Runway](https://runway.com) - Generative media platform for images and video, with an agent, an ads tool and an API.
- [Seedance](https://seed.bytedance.com/en/seedance2_5) - ByteDance Seed's video generation model with reference-based control and video editing.
- [VidCap AI](https://www.veesual.ai) - Tool from Veesual that turns static product visuals from a product feed into short videos.

### Upscaling

- [Claid](https://claid.ai/enhancer) - Upscales product photos 2x, 4x or to set dimensions and removes JPEG artifacts from supplier images.
- [Krea Enhancer](https://www.krea.ai/enhancer) - Upscales images and short videos and can add generated detail, with adjustable strength.
- [Let's Enhance](https://letsenhance.io) - Online upscaler, enhancer and photo restorer that handles several images at once.
- [Magnific](https://www.magnific.com) - Freepik's creative platform, which includes image upscaling to 4K and video upscaling.
- [Pixelcut](https://www.pixelcut.ai/image-upscaler) - Image upscaler with fast and creative modes and a developer API.
- [Topaz Gigapixel](https://www.topazlabs.com/topaz-gigapixel) - Topaz Labs' image upscaling and restoration software.

## General image models

General-purpose models that shops use for fashion images through a chat app or an API. They are not built for garments, so check every detail (see [the checklist](#check-an-ai-fashion-photo-before-posting)).

- [Adobe Firefly](https://www.adobe.com/products/firefly.html) - Adobe's app for generating and editing images, video and audio with Adobe and partner models.
- [Black Forest Labs FLUX](https://bfl.ai/models) - FLUX image and video models offered through an API, with an open-weight image model for self-hosting.
- [ByteDance Seedream](https://seed.bytedance.com/en/seedream5_5) - ByteDance Seed's image generation model with multi-turn editing and transparent-background output.
- [ChatGPT Images](https://help.openai.com/en/articles/11084440-images-in-chatgpt) - Creates images and edits uploaded photos inside ChatGPT on web, desktop and mobile.
- [Google Nano Banana](https://deepmind.google/models/nano-banana/) - Google DeepMind's Gemini-based image generation and editing models, available in the Gemini app and Google AI Studio.
- [OpenAI GPT Image API](https://developers.openai.com/api/docs/guides/image-generation) - OpenAI's API for generating and editing images from text prompts and input images.

## Open-source projects and models

Read the licence before you use any of these in a shop. Most open try-on models are licensed for non-commercial use only, and models trained on non-commercial datasets may carry further limits.

### Virtual try-on models

- [CatVTON](https://huggingface.co/zhengchong/CatVTON) - Lightweight diffusion try-on model whose weights are on Hugging Face; the official GitHub repository now holds only a project page (licence: CC BY-NC-SA 4.0).
- [FASHN VTON v1.5](https://github.com/fashn-AI/fashn-vton-1.5) - Maskless try-on model that works in pixel space, released by FASHN (licence: Apache-2.0; its human parser has a separate licence).
- [FitDiT](https://github.com/BoyuanJiang/FitDiT) - Diffusion transformer try-on model focused on keeping garment detail (licence: CC BY-NC-SA 4.0).
- [IDM-VTON](https://github.com/yisol/IDM-VTON) - Diffusion try-on model for photos taken in the wild, from ECCV 2024 (licence: CC BY-NC-SA 4.0).
- [IMAGDressing](https://github.com/muzishen/IMAGDressing) - Garment-driven human image generation with control over pose and scene, from AAAI 2025 (licence: Apache-2.0).
- [Leffa](https://github.com/franciszzj/Leffa) - Controllable person image generation for virtual try-on and pose transfer, from CVPR 2025 (licence: MIT).
- [OOTDiffusion](https://github.com/levihsu/OOTDiffusion) - Latent diffusion try-on model with outfit fusion, from AAAI 2025 (licence: CC BY-NC-SA 4.0).
- [StableVITON](https://github.com/rlawjdghek/StableVITON) - Latent diffusion try-on model that learns garment-to-person correspondence, from CVPR 2024 (licence: CC BY-NC-SA 4.0).

### Video try-on

- [MagicTryOn](https://github.com/vivoCameraResearch/Magic-TryOn) - Video try-on framework built on a large video diffusion transformer (licence: CC BY-NC-SA 4.0).
- [ViViD](https://github.com/alibaba-yuanjing-aigclab/ViViD) - Video virtual try-on using diffusion models (licence: Apache-2.0).
- [WearAct](https://github.com/TaobaoTmall-AlgorithmProducts/wearact) - Streaming, interactive video virtual try-on (licence: CC BY-NC-ND 4.0).

### Building blocks

- [BiRefNet](https://github.com/ZhengPeng7/BiRefNet) - High-resolution segmentation and matting models for cutting out subjects (licence: MIT).
- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) - Node-based interface and backend for running image and video diffusion workflows (licence: GPL-3.0).
- [Diffusers](https://github.com/huggingface/diffusers) - Hugging Face's PyTorch library for running and training diffusion models (licence: Apache-2.0).
- [DWPose](https://github.com/IDEA-Research/DWPose) - Whole-body pose estimation, used to extract poses for pose-guided generation (licence: Apache-2.0).
- [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) - Image and video restoration and upscaling models (licence: BSD-3-Clause).
- [rembg](https://github.com/danielgatis/rembg) - Background removal as a CLI, Python library, HTTP server or Docker container (licence: MIT).
- [SAM 2](https://github.com/facebookresearch/sam2) - Meta's promptable segmentation model for images and video (licence: Apache-2.0).
- [Upscayl](https://github.com/upscayl/upscayl) - Desktop app for AI image upscaling on Linux, macOS and Windows (licence: AGPL-3.0).

### Open-weight generation models

- [Qwen-Image](https://github.com/QwenLM/Qwen-Image) - Image generation model with an editing variant, Qwen-Image-Edit, for text and appearance edits (licence: Apache-2.0).
- [Wan2.2](https://github.com/Wan-Video/Wan2.2) - Open video generation models, including image-to-video (licence: Apache-2.0).

## Datasets

Mostly for research and model testing. Check the terms below before any commercial use.

- [DeepFashion](https://mmlab.ie.cuhk.edu.hk/projects/DeepFashion.html) - Large clothes database with category, attribute, landmark and retrieval benchmarks; non-commercial research use only, under a signed release agreement.
- [DeepFashion-MultiModal](https://github.com/yumingj/DeepFashion-MultiModal) - Human images with parsing labels, keypoints, DensePose, attributes and text descriptions; non-commercial research use only.
- [DeepFashion2](https://github.com/switchablenorms/DeepFashion2) - Shop and consumer clothing images with landmarks and masks; files need a password from a request form, and the repository states no licence.
- [Dress Code](https://github.com/aimagelab/dress-code) - High-resolution try-on image pairs in three garment categories; non-commercial academic use only, and not released to private companies.
- [Fashionpedia](https://fashionpedia.github.io/home/) - Everyday and celebrity-event fashion images with segmentation masks and fine-grained attributes; annotations under CC BY 4.0, images under their source sites' terms.
- [VITON-HD](https://github.com/shadow2496/VITON-HD) - High-resolution try-on dataset and code from CVPR 2021 (licence: CC BY-NC 4.0).

## Practical guides

### Check an AI fashion photo before posting

Compare every AI image with the real product, side by side, at full size.

1. **Pattern and print.** Stripes, checks and prints keep the same scale, direction and alignment; printed text is spelled correctly.
2. **Buttons, zips and pockets.** Same number, size and position as the real garment.
3. **Stitching, seams and hem.** Seam lines sit where they should; sleeve and hem lengths match the real size.
4. **Colour and fabric.** Colour matches the garment under neutral light; texture, sheen and transparency look the same.
5. **Fit and drape.** The garment fits the way the real size fits, with no impossible folds or stretched areas.
6. **Hands, feet and face.** Count fingers, check jewellery and accessories, and look for merged or extra limbs.
7. **Logos and labels.** Logos keep their exact shape and position; no invented text or labels.
8. **Consistency across a set.** The same model, colour and details appear in every angle of one product.
9. **Platform rules.** Read each marketplace's and social network's image rules before uploading AI images.

- [How to create on-model photos from a product photo (Vietnamese)](https://emageai.studio/blog/huong-dan-tao-anh-nguoi-mau-tu-anh-san-pham) - Step-by-step guide with screenshots, including how to prepare the product photo.
- [What is a packshot? (Vietnamese)](https://emageai.studio/blog/packshot-la-gi) - Packshot types for clothing (flat lay, ghost mannequin, detail) and when a shop needs them.
- [Garment swap on a model photo (Vietnamese)](https://emageai.studio/blog/ghep-quan-ao-vao-anh-nguoi-mau-bang-ai) - Putting a different garment on an existing model photo, with sample prompts and what to check.
- [Prompts for AI fashion photos (Vietnamese and English)](https://github.com/Entersight-Tech/prompt-tao-anh-thoi-trang-ai) - Real prompts behind photos the Emage team rated 5 stars (on-model, pose change, photo edits, makeup and hair), each with its result image, inputs and image model.

### Labelling AI images

- [C2PA](https://c2pa.org) - Open technical standard, called Content Credentials, for recording where a piece of content came from and how it was edited.
- [Content Credentials Verify](https://verify.contentauthenticity.org/) - Web tool to inspect the Content Credentials attached to an image or video.
- [Google Merchant Center: AI-generated content](https://support.google.com/merchants/answer/14743464) - Requires AI-generated product images to carry IPTC DigitalSourceType metadata, and asks merchants not to strip it.
- [IPTC Digital Source Type](https://cv.iptc.org/newscodes/digitalsourcetype/) - Vocabulary for the metadata field that says how an image was made, including the values for AI-generated images.
- [Meta: labelling AI-generated content](https://about.fb.com/news/2024/04/metas-approach-to-labeling-ai-generated-content-and-manipulated-media/) - How Facebook and Instagram apply "AI info" labels and when people should self-disclose AI content.
- [TikTok: About AI-generated content](https://support.tiktok.com/en/using-tiktok/creating-videos/ai-generated-content) - TikTok requires a label on AI-generated content with realistic images, audio or video, and explains how to add it.

### Rights and licences

Use only photos, faces and model images you have the rights to, and get written consent for any real person's likeness. Read each tool's terms on who owns the output and whether your uploads are used for training.

- [EU AI Act (official text)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) - Article 50 requires disclosure when AI-generated or manipulated images resemble real people, objects or places and could pass as authentic.
- [U.S. Copyright Office: Copyright and Artificial Intelligence](https://www.copyright.gov/ai/) - Report series on digital replicas, the copyrightability of AI outputs and the use of copyrighted works in training.

## Related lists

- [Awesome Digital Human](https://github.com/weihaox/awesome-digital-human) - Research resources on human modelling, avatars, clothed people and virtual try-on.
- [Awesome Generative AI](https://github.com/steven2358/awesome-generative-ai) - Generative AI projects and services across text, image, video and audio.
- [Awesome Virtual Try-On](https://github.com/minar09/awesome-virtual-try-on) - Research papers, code, datasets and workshops on virtual try-on.
- [Cool GenAI Fashion Papers](https://github.com/wendashi/Cool-GenAI-Fashion-Papers) - Fashion-related generative AI papers from recent conferences, plus metrics, workshops and products.

## Disclosure

Maintained by Entersight, the team behind Emage AI. Emage is listed under its category like any other tool. Its own updates are in the [Emage AI release notes](https://github.com/Entersight-Tech/emage-ai-release/blob/main/README.en.md).

**Tiếng Việt:** Danh sách do Entersight, đội làm ra Emage AI, duy trì. Emage nằm trong danh mục của nó như mọi công cụ khác. Các bản cập nhật của Emage nằm ở [repo riêng](https://github.com/Entersight-Tech/emage-ai-release). Muốn góp thêm mục, xem [hướng dẫn đóng góp](CONTRIBUTING.md) (tiếng Anh).

## Contributing

Suggestions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

This list is released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
