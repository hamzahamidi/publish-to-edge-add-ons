# How the Edge action compares

Credentials, waiting and certification notes in three tools that publish to Edge.

Checked on 26 September 2026 from the source of [wdzeng/edge-addon](https://github.com/wdzeng/edge-addon/blob/main/src/lib.ts) on `main` and of the npm package [publish-browser-extension](https://github.com/aklinker1/publish-browser-extension) 6.1.1.

| Tool | Credentials | Waits for the upload operation | Waits for the publish operation | Certification notes |
| --- | --- | --- | --- | --- |
| This action | API key and client ID | Yes, every 10 s, up to 60 checks | Yes, every 10 s, up to 60 checks | Form field `notes` |
| wdzeng/edge-addon | API key and client ID | Yes, every 10 s, up to 10 minutes | Yes, every 10 s, up to 10 minutes | The raw text as the request body |
| publish-browser-extension 6.1.1 | API key and client ID | Yes | No | Not sent: the body is `{}` as JSON |
