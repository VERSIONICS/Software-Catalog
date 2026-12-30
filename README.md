# VERSIONICS Research Software Repository

**[Search the live catalog](https://versionics.github.io/Software-Catalog/)** · **[Open the metadata editor](https://versionics.github.io/Software-Catalog/editor.html)**

The catalog lists software releases and links published *VERSIONICS* articles to the versions they describe. **Software archive** identifies a standalone software release. It carries no statement about a manuscript or its review status.

**[Browse records](records/)** · **[Search the public metadata](https://github.com/search?q=repo%3AVERSIONICS%2FSoftware-Catalog+path%3Arecords%2F+language%3AJSON&type=code)** · **[Release checklist](https://github.com/VERSIONICS/Software-Template/blob/main/RELEASE.md)**

## Find and cite software

Search by software name, article title, author, DOI, keyword or catalog ID. In a record, follow `repository_url` to inspect the code and `release_url` for the specific release when supplied. The software DOI identifies software. The article DOI identifies the paper. Cite both where appropriate.

For offline search, download and extract the repository ZIP. Open `index.html` and select the JSON files in `records/`. Local files may be renamed. Published records must use the exact filename `<id>.json`. The catalog skips invalid entries individually. A missing license field does not grant permission to reuse the work.

## Choose a record type

- For a standalone release, select **仅存档软件版本 · Software archive**. Enter the software creators, license and fixed GitHub Release URL. If this version has a software DOI, enter it in `software_doi`. Otherwise leave the field empty. You can add the DOI later using the same record ID. Export adds `record_type` with the value `software_archive` to the 16 standard fields. The editor leaves the article title, article DOI, article URL, affiliations and ORCIDs empty. Check the summary, keywords and assets for private information.
- For a published paper, leave the checkbox clear. Use the 16 standard fields, including the paper title and its DOI or public URL.

## Add or update an entry

1. Use an unused ID in the form `VERSIONICS-YYYY-NNNN`. For a new software project, start a repository under VERSIONICS with that name using [Software-Template](https://github.com/VERSIONICS/Software-Template). If a new article reviews another release of an existing project, use a new record ID and keep the original software repository. Retain the earlier article record, release tags and assets. Upload authorized source, documentation and examples there. Use GitHub Releases for versioned installers.
2. Open the [editor](https://versionics.github.io/Software-Catalog/editor.html) or download [editor.html](editor.html) for offline use. Enter the original repository ID when reusing an existing project. For a correction, import the current JSON and keep the record ID. Enter the public metadata. Use the exact version being archived. For a published release, copy its fixed GitHub URL ending in `/releases/tag/<tag>` into `release_url`. Avoid the moving latest-release link.
3. Review the preview. Save the JSON with its original ID as filename. With write access, [upload the record](https://github.com/VERSIONICS/Software-Catalog/upload/main/records) to the `records` directory and review the changes before committing. For corrections, check the diff to ensure that you are editing the intended record.
4. Check the record, the download and any article link as a reader. Never post private manuscripts, review reports, credentials or confidential data, even temporarily.

[中文编辑说明](EDITOR.zh-CN.md)
