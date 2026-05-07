# UptimeRobot Widget
![Preview](./preview.png)

## Installation
1. Create a directory named `widgets` in the same folder as your Glance setup
2. Copy and paste [uptime-robot.yml](./uptime-robot.yml) into your widgets directory
3. In the main glance config, add the following under any other the widgets sections like so:

```yaml
widgets:
  - $include: widgets/uptime-robot.yml
```

## Environment Variables
- `UPTIME_ROBOT_URL` - The URL of your public status page
- `UPTIME_ROBOT_API_KEY` - The API key obtained from your UptimeRobot dashboard

## Configuration
### Change Refresh Frequency
Edit the `cache` key. Example values: `1m` (one minute), `10m` (10 minutes)

### Change Default Row Count
By default, all monitors are shown.

If you have a large number of monitors you may want to limit the number that are shown by default (the rest are expandable with a "Show more" button).

To do this, find this line:
```go
 {{ $defaultRows := 0 }} {{/* The number of rows to show before a "Show more" button, set to 0 to always show all */}}
 ```
 and change `0` to the number of rows you want, e.g. `5`