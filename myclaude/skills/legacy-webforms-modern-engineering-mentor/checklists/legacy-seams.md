# Legacy Seam Checklist

Look for seams around:

- Database calls
- Stored procedures
- Entity Framework contexts
- ADO.NET connections
- Web service clients
- REST/SOAP API calls
- Email senders
- File system access
- FTP/SFTP
- DateTime.Now
- Guid.NewGuid
- ConfigurationManager
- HttpContext.Current
- Session
- ViewState
- Request.QueryString
- Response.Redirect
- Static helper classes
- New object creation inside methods

Preferred seam:

- Extract pure logic first.

If not possible:

- Wrap the painful dependency.

Exception — if a dependency **prevents the app from running at all** (e.g. a
vendor API that blocks dev/QA), wrap *that* dependency first, before extracting
logic. You cannot get anything under test locally until a fake can stand in for
it. See `workflows/vendor-blocked-under-test-workflow.md`.
