# VERSIONICS 主账号操作说明

[在线检索](https://versionics.github.io/Software-Catalog/) · [打开录入页](https://versionics.github.io/Software-Catalog/editor.html)

组织所有者用自己的 GitHub 账号登录。进入 VERSIONICS 后，在新建仓库时检查 Owner 为 VERSIONICS。其他编辑如需加入，应使用各自的账号。

## 选择记录类型

- **仅存档软件版本**。勾选录入页的“仅存档软件版本 · Software archive”，按软件公开署名填写开发者。必须填写软件许可和固定发布链接。该版本已有软件 DOI 时请填写，尚未分配则留空，日后可沿用原编号补录。导出的 JSON 增加 `record_type` 字段，取值为 `software_archive`。论文题名、论文 DOI、论文网址、作者单位和 ORCID 自动留空。请检查软件简介、关键词和附件，避免披露未公开的文稿信息。
- **关联已公开论文**。保留默认选项，使用原有 16 个字段。填写论文题名、署名及论文 DOI 或公开网址，软件 DOI 单独填写。

## 录入一款软件

1. 在 [总目录](records/) 确认一个未用编号。格式为 `VERSIONICS-年份-四位序号`，每条记录对应一个软件版本。仅更正原记录时沿用原编号。
2. 首次收录软件时，打开 [Software-Template](https://github.com/VERSIONICS/Software-Template) → **Use this template → Create a new repository**。Owner 选择 **VERSIONICS**，名称填完整编号。建议在整理阶段选择 Private，再核对授权范围并公开可发布的内容。同一款软件收录新版本时，请分配新收录编号，在原软件仓库发布该版本，并保留旧记录。
3. 在软件仓库选 **Add file → Upload files**，拖入获准发布的源码、文档和示例。网页上传每个文件最多 25 MiB。更新 README、引用信息和许可说明，移除模板占位内容，核对后点 **Commit changes**。
4. 在软件仓库打开 **Releases → Draft a new release**，选取经测试的版本标签，填写版本说明，附安装包或压缩包。每个发布附件须小于 2 GiB。发布后复制以 `/releases/tag/具体标签` 结尾的固定链接，填入 `release_url`。不要使用随版本变化的 latest 链接。
5. 打开[录入页](https://versionics.github.io/Software-Catalog/editor.html)，也可下载 `editor.html` 离线使用。首次收录时留空“原仓库编号”。后续版本入库时，填写新收录编号，并将原软件仓库名称填入“原仓库编号”。按记录类型填写软件名、版本、发布日期及相关信息。只录入已准许公开的信息，未公开原稿、审稿记录及含个人信息的原始数据不放入公开仓库。
6. 保存 JSON，检查文件名与编号一致。进入 [总目录的上传页](https://github.com/VERSIONICS/Software-Catalog/upload/main/records)，选取生成的文件，检查变更并提交。网页只提交您明确选择的文件。完成后检查目录与软件链接，确认读者能找到指定版本。

## 更新和检索

- 更正已有记录时先从总目录下载原 JSON，在编辑页导入，核对编号，再用同一文件名提交。删除浏览器给重复下载文件附加的 `(1)` 等后缀。持续保留论文使用的版本标签和发布附件。
- 离线检索时打开 `index.html`，选择一条或多条 JSON 记录。本地可使用重命名的文件。正式发布的文件名必须与记录编号一致，格式为 `编号.json`，目录会逐条跳过不合格记录。可按题名、作者、关键词、DOI、版本和年份筛选。页面只在当前浏览器内读取所选文件。导入操作不会向 GitHub 上传内容。
- 已启用 GitHub Pages 的公开目录可直接在线检索。变更发布需要一些时间，以仓库内 JSON 为准。公开目录只放经核准的元数据。请勿将保密文件上传后再删除，提交历史可能仍然可读。

[网页上传说明](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository) · [版本发布说明](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)
