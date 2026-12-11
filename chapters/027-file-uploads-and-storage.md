# Chapter 027: File Uploads and Storage

## The upload pipeline

A file upload is untrusted input. A safe flow checks who may upload, enforces size and count limits, validates the real file type, gives the object a generated name, stores it outside the application process, and records metadata. Avoid trusting the original filename or a browser-provided `Content-Type` header.

Nest's default Express adapter uses Multer integration for multipart form uploads. Install the platform package that matches your adapter and use `FileInterceptor` for a single field.

```ts
@Controller('documents')
export class DocumentsController {
  @Post()
  @UseInterceptors(FileInterceptor('file', {
    limits: { fileSize: 5 * 1024 * 1024 }, // 5 MiB
  }))
  upload(@UploadedFile() file: Express.Multer.File) {
    if (!file) throw new BadRequestException('file is required');
    return { received: true, size: file.size };
  }
}
```

This in-memory example only demonstrates the API shape. Do not return buffers, local paths, or private metadata to a public client. Production code should use a storage service and robust file inspection.

## Validate and name files safely

Define allowed formats and maximum size as product rules. Check magic bytes or parse the content with a trusted library; extensions and MIME headers alone can be spoofed. Reject path separators and control characters in original names. Generate an opaque storage key such as a UUID and keep the original display name separately after sanitizing it.

```ts
const allowed = new Set(['image/png', 'image/jpeg']);
if (!allowed.has(file.mimetype)) {
  throw new BadRequestException('Only PNG and JPEG files are accepted');
}
```

For security-sensitive uploads, verify that the bytes match the claimed format, scan for malware, and consider image re-encoding. Uploaded HTML or SVG may execute active content when served from the same trusted origin.

## Store objects outside the web process

Use private object storage for user files. A storage provider can issue a short-lived signed upload URL so a large file travels from the browser to storage without occupying the API server. The API still authenticates the user, creates a constrained upload record, and verifies the uploaded object afterward. Signed URLs should be short-lived, limited to one object key and content constraints, and never logged publicly.

Keep only metadata in a database: owner ID, object key, detected content type, size, checksum, upload status, and timestamps. Authorize every download; use a short-lived signed download URL or stream through an authorization-aware endpoint.

## Multiple files and adapter notes

Nest's `FilesInterceptor` handles repeated file fields; `FileFieldsInterceptor` handles named groups. Set explicit limits and validate every file. Fastify has different multipart support; check the Nest adapter documentation rather than copying Express-specific Multer code.

For large downloads, stream data instead of loading the whole object into memory. Add cleanup for abandoned uploads, expiration rules, and quotas. Treat client-supplied filenames, sizes, and content types as claims, not facts.

## Exercises and answers

1. **Why isn't `.png` extension validation enough?** Answer: A renamed executable or HTML document can have a `.png` name. Inspect content bytes with an appropriate parser or signature check.
2. **Why generate a storage key?** Answer: It avoids path traversal, collisions, and exposing user-controlled filenames as paths.
3. **Where should access control happen for downloads?** Answer: Before returning data or creating a signed URL; authorization must check the requesting user against the file owner or access policy.

## Challenge

Design an avatar upload endpoint with a 2 MiB limit and private storage.

### Example solution

Require an authenticated user, accept one file, enforce the size limit at the multipart layer, inspect the actual image format, and re-encode it to a known safe format. Store it under a generated key in private object storage. Save the key and owner in the database, replacing the previous avatar only after success. Return a safe avatar identifier or authorized URL, never the bucket credentials or filesystem path.

## Key takeaways

- Every uploaded byte is untrusted.
- Validate content, size, authorization, and quotas.
- Prefer private object storage, generated keys, and authorized downloads.

## Further reading

- [NestJS file upload](https://docs.nestjs.com/techniques/file-upload)
