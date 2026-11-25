# Alternate personal homepage

- Main: https://hf618.github.io/
- Alternate: https://hf618.github.io/profile.html

GitHub Pages' existing Jekyll build renders `profile.html` from `index.html` using `include_relative`. Both pages use the same styles, publication script, images, and videos. Keep editing `index.html` for shared content.

The applicant authorized the alternate attribution on 2026-11-02. Company English name/link/logo were checked against https://xyz-eai.com/en/index.html and https://xyz-eai.com/en/static/picture/news/7.png on that date.

The logo is the official unmodified light-background PNG from the company's news page: white background, dark lettering, and blue emblem. The displayed company title is English only, per the applicant's 2026-11-02 revision.

## Maintenance

Edit the shared experience entries in `index.html`. Its `<!-- profile-extra-experience -->` marker belongs at the end of the experience list. The alternate template replaces that marker with the XYZ Embodied AI entry during the Pages build. Edit that entry in `profile.html`.

After a change, check that the main page shows Tencent Hunyuan and Horizon Robotics, and that the alternate also shows XYZ Embodied AI with its dates, topic, and logo. Both pages inherit the same biography and publication list.

No email, CV, recommendation letter, or school routing is changed by this website variant.

## Logo whitespace cropping

The shared stylesheet uses `.experience-logo-crop` viewports to remove surrounding whitespace without changing the original artwork. Horizon is cropped on both pages; XYZ is cropped on the alternate. Both preserve the full emblem and text with safety padding. The viewport fits the existing 82px desktop / 58px mobile logo column. If source logo dimensions or artwork change, remeasure the crop before updating.
