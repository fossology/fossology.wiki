# Kotoba (custom text phrases)

Kotoba finds your own text phrases in uploaded files and applies the licenses you linked to
each phrase. Use it for wording that the license scanners do not know, for example a company
license notice or a sentence that always means "this file is MIT".

Kotoba is new in FOSSology 4.8.0.

## How it works

1. An administrator saves a phrase and links licenses to it. Each license is either **added**
   or **removed** when the phrase is found.
2. When you upload with the decider rule **Kotoba Analysis**, the Kotoba agent searches every
   file for the active phrases.
3. For each match it records the license changes on that file, with the comment and
   acknowledgement you saved for the phrase.
4. If nothing contradicts the result, the decider concludes the file.

Phrases apply to all groups. That is why only administrators can create them.

## Manage phrases

Go to **Admin > Text Management**.

| Menu | What it does |
| --- | --- |
| List | All phrases with their licenses, details and actions (edit, active switch, delete). |
| Add | Create a phrase. |
| Import > CSV/JSON Import | Load phrases from a file. |
| Export > CSV Export All / JSON Export All | Download all phrases. |

[[img/kotoba/phrase-list.png|alt=Kotoba phrase list]]

### Add a phrase

[[img/kotoba/add-phrase.png|alt=Add a Kotoba phrase]]

1. Go to **Admin > Text Management > Add**.
2. Pick licenses in **Add License** (green) or **Remove License** (red). Each one gets a row.
3. Optional: per license, enter a license text, an acknowledgement and a comment. They are
   copied to every file where the phrase is found.
4. Enter the phrase in **Text**.
5. Leave **Active** switched on and click **Save**.

**Pull from Bulk Data** fills the form from an existing bulk scan (text and licenses). Check
the text before you save it, a short bulk text can match far more files as a phrase.

### Switch a phrase off

Use the switch in the **Actions** column of the list. Inactive phrases are ignored on the next
scan. Results already written stay as they are.

### Import and export

Exports are offered as a download after a short confirmation page.

The JSON format is an array of objects:

```json
[
  {
    "text": "Licensed under the Example Public License.",
    "is_active": true,
    "licenses": [
      {"shortname": "MIT", "removing": false, "comment": "", "acknowledgement": ""},
      {"shortname": "BSD-3-Clause", "removing": true}
    ]
  }
]
```

Use the key `licenses`, as written by the export. A phrase that already exists is reported as
"up to date" and not added twice.

The CSV export has one row per phrase and license, with the columns `Text`, `Created Date`,
`Is Active`, `Created By`, `Group`, `License Shortname`, `Removing`, `Comment`, `License Text`,
`Acknowledgement`.

## Scan with Kotoba

- **Upload page and Schedule Agents:** tick the decider rule **Kotoba Analysis
  (auto-conclude the kotoba findings if no contradiction is found)**.
- **REST API:** `"kotoba_bulk": true` in `analysis` (API v1) or `"kotoba": true` (API v2).
- **Default agents of a user:** Kotoba can be preselected in **Admin > Users > Edit User
  Account**.

## See the results

Open a file in the clearing view (**Change concluded License**):

- The license table shows the changes with the source **Kotoba**.
- The **Kotoba History** box lists the phrases found in the file. Click a phrase to highlight it
  in the text.

[[img/clearing/kotoba-file.png|alt=File concluded by Kotoba]]

## Turn a bulk scan into a phrase

In the bulk dialog of the clearing view, administrators see the option **Add text phrase to
custom phrase table**. With it ticked, the bulk text and its licenses are also saved as a
Kotoba phrase.

## Settings

**Admin > Customize > Kotoba Agent Delimiters** adds characters that split text into words.
Space, comma, tab, newline, carriage return and form feed are always delimiters.

## Tips

- Use a sentence that is unique for the license. Short or common wording matches files you did
  not mean.
- Test a new phrase on one upload before you rely on it for all groups.
- Removing a license that was not found in a file does no harm, it is only recorded.
