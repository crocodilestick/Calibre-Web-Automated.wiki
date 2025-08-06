
# 🌍 Translating Calibre-Web Automated

- 💡 When using Calibre-Web Automated, you may see a notification if your language is missing translations. You can also open your `.po` file in PoEdit or another editor to see which entries are still untranslated (`msgstr ""`).
- 🎯 If you want to help but aren't sure which strings are most important, focus on those that appear in the web interface or are marked as fuzzy/incomplete.

# 📈 Current Translation Status (updated automatically)

<div style="place-self: center;">

<!-- TRANSLATION_STATUS_START -->
| Language | Total Strings | Untranslated | Completion |
|---|---|---|---|
| Czech (cs) | 904 | 229 | 74% |
| German (de) | 904 | 0 | 100% |
| Greek (el) | 904 | 207 | 77% |
| Spanish (es) | 904 | 126 | 86% |
| Finnish (fi) | 904 | 346 | 61% |
| French (fr) | 904 | 113 | 87% |
| Galician (gl) | 904 | 79 | 91% |
| Hungarian (hu) | 904 | 396 | 56% |
| Indonesian (id) | 904 | 77 | 91% |
| Italian (it) | 904 | 40 | 95% |
| Japanese (ja) | 904 | 79 | 91% |
| Khmer (km) | 904 | 512 | 43% |
| Korean (ko) | 904 | 39 | 95% |
| Dutch (nl) | 904 | 59 | 93% |
| Norwegian (no) | 904 | 234 | 74% |
| Polish (pl) | 904 | 126 | 86% |
| Portuguese (pt) | 904 | 58 | 93% |
| Portuguese (Brazil) (pt_BR) | 904 | 79 | 91% |
| Russian (ru) | 904 | 265 | 70% |
| Slovak (sk) | 904 | 57 | 93% |
| Slovenian (sl) | 904 | 39 | 95% |
| Swedish (sv) | 904 | 139 | 84% |
| Turkish (tr) | 904 | 403 | 55% |
| Ukrainian (uk) | 904 | 422 | 53% |
| Vietnamese (vi) | 904 | 328 | 63% |
| Chinese (Simplified, China) (zh_Hans_CN) | 904 | 57 | 93% |
| Chinese (Traditional, Taiwan) (zh_Hant_TW) | 904 | 123 | 86% |
<!-- TRANSLATION_STATUS_END -->

</div>

# 🚀 How to Contribute Translations to Calibre-Web Automated

Help make Calibre-Web Automated accessible to users around the world by improving translations! Follow these steps to add or update translations for your language:


## 1️⃣ &nbsp;Find Your Language's Translation File
- 🌐 Navigate to the [translations section of the CWA repository](https://github.com/janeczku/calibre-web/tree/master/cps/translations).
- 🗂️ Locate the folder for your language (e.g., `de` for German, `fr` for French).
- 📥 Download the `messages.po` file from `cps/translations/<your_language>/LC_MESSAGES/messages.po`.


## 2️⃣ &nbsp;Edit the Translation File
- 📝 Use a translation editor such as:
  - [PoEdit](https://poedit.net/download) (free desktop app)
  - [Loco's free online .po editor](https://localise.biz/free/poeditor)
- ✍️ Open the `messages.po` file and:
  - ➕ Add translations for any empty entries (`msgstr ""`)
  - 🔄 Improve or correct existing translations as needed


## 3️⃣ &nbsp;Submit Your Changes
- 🔙 Return to the translation file in the GitHub repo.
- ✏️ Click the pencil icon to edit, or fork the repository if you prefer to work locally.
- 📤 Replace the existing `messages.po` file with your updated version.
- 🚀 Submit a Pull Request (PR) with a short description of your changes.


## 4️⃣ &nbsp;Review & Merge
- 👀 The project maintainers will review your PR and merge it if everything looks good.
- 🎉 Your translations will be included in the next release!

---


**💡 Tips:**
- ✏️ Only edit the `msgstr` fields—do not change the `msgid` values.
- ❓ If you have questions, open an issue or ask in the project's community channels.
- 🌎 You can contribute translations for any language, even if it is not yet listed—just create a new folder following the existing structure.


## 🛠️ Translation Conventions & Best Practices

- ✏️ Only edit the `msgstr` fields—do not change the `msgid` values.
- 🧹 Try to keep translations clear, concise, and consistent with the style of the app.
- 💬 If you see a translation that could be improved, feel free to suggest changes!
- 📚 For technical terms, try to match the terminology used in your language's ebook apps or platforms.


## 📚 Resources

- [GNU gettext manual](https://www.gnu.org/software/gettext/manual/gettext.html)
- [PoEdit documentation](https://poedit.net/docs)
- [Localization best practices](https://localizationlab.org/resources/)


## 🛠️ Troubleshooting

- 🆘 If you have trouble editing or submitting your `.po` file, open an issue on GitHub or ask in the project's community channels.
- 🌍 If your language is not listed, you can create a new folder using the same structure as other languages.
- ⚠️ If you see errors after submitting a translation, check for syntax issues (e.g., missing quotes or special characters).

<br>

---

<br>


🙏 Thank you for helping make Calibre-Web Automated better for everyone! Your contributions make a real difference to users worldwide ❤️
