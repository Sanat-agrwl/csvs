# csvs

This repository contains translated CSV files for AudioCaps captions across nine Indic languages.

## Files

- `Translated_CSVs/english_captions.csv`: Original English AudioCaps captions.
- `Translated_CSVs/bn_translations_llm.csv`: Bengali translations.
- `Translated_CSVs/gu_translations_llm.csv`: Gujarati translations.
- `Translated_CSVs/hindi_translations_llm.csv`: Hindi translations.
- `Translated_CSVs/joint_translations.csv`: Combined translations dataset.
- `Translated_CSVs/kn_translations_llm.csv`: Kannada translations.
- `Translated_CSVs/ml_translations_llm.csv`: Malayalam translations.
- `Translated_CSVs/mr_translations_llm.csv`: Marathi translations.
- `Translated_CSVs/pa_translations_llm.csv`: Punjabi translations.
- `Translated_CSVs/ta_translations_llm.csv`: Tamil translations.
- `Translated_CSVs/te_translations_llm.csv`: Telugu translations.

## Translation prompt

The following system prompt was used with GPT-4o-mini to translate all AudioCaps captions into the nine Indic languages. The placeholder `{LANGUAGE}` is replaced with the target language name at runtime (for example, "Hindi" or "Tamil").

> *You are a professional translator specializing in audio and environmental sound descriptions. Translate the following English audio caption to* `{LANGUAGE}`.
>
> *Rules:*
> 
> - Preserve ALL sound-specific vocabulary (crackling, hissing, sizzling, revving, whooshing).
> - Render onomatopoeia using culturally natural equivalents in the target language.
> - Never leave English sound words untranslated or omit them.
> - Keep compound sound descriptors intact ("chirping birds", "crackling fire").
> - Output only the translated caption --- no explanations.
