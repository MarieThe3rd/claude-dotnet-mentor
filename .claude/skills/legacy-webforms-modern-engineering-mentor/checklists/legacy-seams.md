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
