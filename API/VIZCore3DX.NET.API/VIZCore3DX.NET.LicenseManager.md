## LicenseManager (`VIZCore3DX.NET.Manager.LicenseManager`)
Base: VIZCoreBase
License Manager

### Properties
- `LicenseMethods LicenseMethod { get }` -- License authentication type
- `DateTime AuthenticationTime { get }` -- Initial authentication time
- `Products Product { get }` -- Authenticated product

### Methods
- `Boolean IsAuthentication()` -- Check if authenticated. Returns True if authenticated
- `LicenseResults LicenseFile(String path)` -- Set license file (*.lic)
- `LicenseResults LicenseFile(String path, Products product)` -- Set license file with product specification
- `LicenseResults ReconnectServer()` -- Reconnect to license server using existing connection info
- `LicenseResults LicenseServer(String ip, Int32 port)` -- Set license server by IP and port
- `LicenseResults LicenseServer(String ip, Int32 port, Products product)` -- Set license server with product specification
- `Void DisconnectServer()` -- Disconnect from license server
- `LisenceServerCurrentStatus GetLicenseServerCurrentStatus()` -- Get license server current status
- `LisenceServerCurrentStatus GetLicenseServerCurrentStatus(Int32 timeout)` -- Get license server current status with timeout
- `List<Products> GetLicenseServerProducts()` -- Get license server product information
