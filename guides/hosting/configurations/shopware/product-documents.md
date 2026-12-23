---
nav:
  title: Product documents
  position: 25

---

# Product Documents Configuration

::: info
Product documents are available since Shopware 6.7.17.0.
:::

Merchants can attach documents, such as manuals, data sheets or certificates, to products.
The settings on this page decide which files a document can have, and when Shopware deletes the files it no longer needs.
For the data model and how clients read the documents, see [Products](../../../../concepts/commerce/catalog/products.md#product-documents).

## File types and size

Configure the allowed file types and the largest file in `config/packages/shopware.yaml`, for example to add Excel files and allow up to 50 MB:

<<< @/docs/snippets/config/product_documents.yaml

| Setting              | Default                   | Description                                                                  |
| -------------------- | ------------------------- | ---------------------------------------------------------------------------- |
| `allowed_extensions` | PDF, DOCX, JPG, JPEG, PNG | File types a document can have. Your list replaces the default.              |
| `max_file_size`      | `20M`                     | Largest file of a document, in bytes or with a unit such as `K`, `M` or `G`. |

Shopware keeps only the file types that public media accepts, `shopware.filesystem.allowed_extensions`.
To allow a file type that public media doesn't accept, add it to both lists.

A plugin can change the allowed file types as well, with the `ProductDocumentAllowedExtensionsEvent`.
The event receives the list from `shopware.yaml`, and `setAllowedExtensions()` changes it.

Shopware checks the files whenever a document is saved, through the Administration or the Admin API, and when the file of a document is replaced in the media library.
A file has to exist, be public, be stored in the shop, and stay within both settings.
Otherwise, the request fails with one of these error codes:

* `PRODUCT_DOCUMENT_FILE_NOT_FOUND`
* `PRODUCT_DOCUMENT_FILE_PRIVATE`
* `PRODUCT_DOCUMENT_FILE_EXTENSION_NOT_ALLOWED`
* `PRODUCT_DOCUMENT_FILE_SIZE_UNKNOWN`, also for links to files on another server
* `PRODUCT_DOCUMENT_FILE_TOO_LARGE`

Since Shopware 6.7.18.0, the document form in the Administration uses `allowed_extensions` and `max_file_size`.
It shows merchants the allowed file types and size, and refuses other files.

To read both values in an integration, use the Admin API route `GET /api/_action/product/document-upload-settings`.

## Upload limits

A file passes your web server before it reaches Shopware, and the web server has its own size limit.
When you raise `max_file_size`, make sure that the web server allows files of that size too.

For example, the [Nginx configuration](../../../../resources/references/config-reference/server/nginx.md) for Shopware allows up to 128 MB.
To allow documents of up to 200 MB, set both `max_file_size` in Shopware and `client_max_body_size` in Nginx to `200M`.
If you only raise `max_file_size`, Nginx still refuses files above 128 MB.

With presigned uploads (`shopware.media.presigned_upload.enabled`), files go straight to the storage, so the web server limit doesn't apply.

## Unused files

The media library has a default folder for document files, "Product Document Media".
The scheduled task `product_document.media.cleanup` runs once a month and deletes files from that folder that no document uses and that are older than a day.

To keep these files, deactivate the task:

```bash
bin/console scheduled-task:deactivate product_document.media.cleanup
```
