---
name: blog-illustrator
description: Create or revise a Hugo post cover that fits the blog's visual style. Use for "illustrate this post", "make a matching cover", or a series cover after drafting.
allowed-tools: Read Edit Write Grep Glob AskUserQuestion
metadata:
  author: blog-skills
  version: "1.0.0"
---

# Blog Illustrator

Turn the post's central moment into a recognizable cover. Work from the draft after `blog-writer` and before editorial review and translation. Leave article prose, inline diagrams, publication settings and promotion to their own workflows.

## Instructions

### 1. Find the visual language

Read the target post, `blog-config.md` and the site's image and translation conventions. Use the author's selected references first. Open the previous installment and two or three close covers as images, side by side if possible. Check dimensions, framing, character proportions, light, texture and how the theme crops thumbnails. A filename or alt text alone won't tell you what to match.

Identify what to keep across the series and what belongs only to the previous story. For example, a blue gopher and white robots lit by amber desk lamps against a cool, softly focused room might recur. A giant alarm clock belongs to the story about waiting.

### 2. Choose a new scene

Extract the reader shift and find a physical action that makes it visible at phone size. Write a short art direction note naming the subject, gesture, key prop, framing, light and exclusions. Compare it with the nearest cover. Change the action, blocking or viewpoint until the two posts are distinguishable at a glance.

Favor a strong silhouette and one readable focal point. Keep essential faces and props within the common crop. For a multilingual post, prefer visual cues that work in either language. Avoid inventing UI, decorative text or logos that could imply an endorsement. Leave private screenshots, unpublished names, real identifiers and sensitive context out of the art, prompts, filenames and metadata.

### 3. Make the cover

Use the available image tool with the brief and permitted style references. Supply only the visual details needed for the scene. Honor the author's choice of tool and any restrictions on sharing source assets. Keep trials outside published directories.

If generation is unavailable, consider a new composition from the author's own reusable artwork. Isolate subjects with clean edges, match scale and light, rebuild occluded backgrounds, add contact shadows and inspect the joins. A new crop of the old scene rarely tells a new story. If the available material cannot support the brief, give the author a ready-to-use prompt and explain the missing input. Never link to an image that does not exist.

### 4. Integrate and verify

- For a typical Hugo site, save the selected image at `static/images/posts/<source-post-stem>/cover.png`. Follow local paths and format conventions. Preserve an approved original while trying revisions.
- Use the public URL without `static` in the source post's `image` field. If the site also expects a leading Markdown image, add or update it once with concise alt text describing the scene. Check the theme to avoid a double cover. For an image-only request, return the file and proposed markup without editing posts.
- Reuse the same artwork across languages when appropriate. Respect inherited metadata and localize body alt text in existing translations within scope. Leave creation of new translations to the translation step.
- Inspect the final file at full resolution, then beside its neighbors at card and phone sizes. Look for clipped faces, illegible props, repeated details, halos and accidental text. Check the actual file format, dimensions and private metadata. When integrating, build with drafts and future posts enabled in a private destination and verify the rendered image URL, alt text and social metadata where supported.
- Return the cover, its path, what guided the design, checks performed and any limitations. Keep only the selected artwork in the post's asset directory. Leave publishing to the author.

## Examples

- "Make a cover for the next post about agent identities." Keep the established characters. Show two robots wearing distinct badges that a reader can tell apart without reading tiny names. Check the badges survive the card crop.
- "The translated post has a different title. Can we reuse the cover?" Inspect the existing art for embedded language. Reuse a text-free cover and translate its alt text. If lettering carries the story, propose a shared visual substitute or a localized variant.

## Troubleshooting

- **No coherent archive.** Use a supplied visual reference or ask which existing piece should set the direction. Avoid importing another blog's mascots by default.
- **Looks good full size but fails on mobile.** Enlarge the distinguishing gesture or prop, move it away from cropped edges and remove competing details before adding labels.
- **Image appears twice or is missing.** Compare the rendered article and social tags with a working neighboring post. Check the theme's automatic cover rendering, filename case, URL prefix and translation inheritance.
