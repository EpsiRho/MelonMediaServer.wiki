# Settings Endpoints
Many of Melon's settings can be changed via an Endpoint, but not all of them. Currently, the following settings are exposed via an Endpoint:

### Melon Scanner Settings
- [View Library Paths](api/ScannerSettings)
- [Set Library Paths](api/ScannerSettings)
- [View Artist Split indicators](api/ScannerSettings)
- [Set Artist Split indicators](api/ScannerSettings)
- [View Genre Split Indicators](api/ScannerSettings)
- [Set Genre Split Indicators](api/ScannerSettings)

### Plugin Settings
- [View Plugins](api/PluginSettings)
- [Disable Plugin](api/PluginSettings)
- [Enable Plugin](api/PluginSettings)
- [Rescan Plugins folder](api/PluginSettings)
- [Reload Plugins](api/PluginSettings)

### Database Settings
- [Backup Database](api/DatabaseSettings)
- [View Backups](api/DatabaseSettings)
- [Load from backup](api/DatabaseSettings)
- [Reset DB](api/DatabaseSettings)
- [Export Playlist](api/DatabaseSettings)
- [Import Playlist](api/DatabaseSettings)
- [Queue Cleanup Frequency](api/DatabaseSettings)

### Updates
- [Check For Updates](api/Updates)
- [Update Melon](api/Updates)

---
## Missing Settings
The following settings are not exposed via an endpoint, but can be changed via the Console Menu:

### Plugins
- Plugins can expose their own settings UI, but have no standardized way of exposing endpoints for settings. Plugins *can* make settings endpoints, but unless the client suppose plugins too, default Melon clients wont know about them. 
	- In the future, I'd like to make a standardized way for plugins to expose settings.

### Network Settings
These settings affect the Melon server, or require a server restart.
- Edit MongoDb Connection
- Edit Listening URL
- Configure HTTPS

### Console Customization
- The console has settings for language and console colors, but these are not exposed with an endpoint.


