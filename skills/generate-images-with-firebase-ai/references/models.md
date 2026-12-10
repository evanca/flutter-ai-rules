# Models and output controls

## Model IDs

Image model IDs churn faster than anything else here. Treat any ID written
down, including these, as a starting guess to confirm rather than a fact.

Use the latest stable image model on the
[Firebase AI Logic models page](https://firebase.google.com/docs/ai-logic/models).
That is `gemini-nano-banana-3` (Nano Banana 3), stable since 8 December 2026,
which the page calls its flagship model for image generation and
conversational editing. On the Agent Platform Gemini API (formerly Vertex AI),
the page marks it a short-term availability model.

The other stable image models are `gemini-nano-banana-2.1` (Nano Banana 2.1),
the fast, cost-efficient workhorse, `gemini-3.1-flash-image` (Nano Banana 2),
`gemini-3.1-flash-lite-image` (Nano Banana 2 Lite) and `gemini-3-pro-image`
(Nano Banana Pro). All of them need the Blaze plan.

The original Nano Banana, `gemini-2.5-flash-image`, is shut down. Firebase AI
Logic retired it on 2 October 2026 and names `gemini-nano-banana-3` as its
replacement, so code that still calls it fails like a misspelled ID.

Confirm what your project can actually reach before debugging a failing call,
since a retired or misspelled ID and an unbilled project fail in similar ways:

```bash
curl -s "https://generativelanguage.googleapis.com/v1beta/models?key=$GEMINI_API_KEY" | grep '"name"'
```

That list covers every model the Gemini API serves. Firebase AI Logic supports
only the ones on its models page, so pick from the page, not the list.

## No Imagen

Firebase AI Logic shut down every Imagen model on 30 June 2026, and
`firebase_ai` 4.0.0 removed `imagenModel` with them. Use a Gemini image model
for text-to-image too. It returns one image per call, so make several calls
when you want candidates. It has no negative-prompt field, so describe the
scene you want instead of listing what to leave out.

## `ImageConfig`, the only reliable size control

```dart
GenerationConfig(
  responseModalities: [ResponseModalities.text, ResponseModalities.image],
  imageConfig: ImageConfig(
    aspectRatio: ImageAspectRatio.landscape16x9,
    imageSize: ImageSize.size2K,
  ),
)
```

Aspect ratios in `ImageAspectRatio`: `square1x1`, `portrait9x16`,
`landscape16x9`, `portrait3x4`, `landscape4x3`, `portrait2x3`, `landscape3x2`,
`portrait4x5`, `landscape5x4`, `portrait1x4`, `landscape4x1`, `portrait1x8`,
`landscape8x1`, `ultrawide21x9`.

Sizes in `ImageSize`: `size512`, `size1K`, `size2K`, `size4K`.

Note what is missing. 2:1 is not on the list, and neither is any other ratio you
might reasonably want. If yours is absent, asking for it in the prompt text is a
suggestion the model frequently ignores, so measure the returned image and lay
out from the measurement. Both fields are optional, and the enums grow between
releases, so check the installed package rather than assuming this list is
current:

```bash
grep -A 3 "enum ImageAspectRatio" ~/.pub-cache/hosted/pub.dev/firebase_ai-*/lib/src/image_config.dart
```

## Cost

Image generation is billed per generated image and is far more expensive than
text. Two consequences are worth designing around from the start.

A retry costs the same as the first try, so make failure states offer retry
deliberately rather than looping automatically.

An end-to-end test suite spends real money per run, roughly 30 to 60 seconds
and a live billed generation per pass. That argues for running it occasionally
against localhost rather than on every commit.
