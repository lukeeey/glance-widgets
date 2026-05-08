# Jersey Customer & Local Services Wait Times
![Preview](./preview.png)

## Installation
1. Create a directory named `widgets` in the same folder as your Glance setup
2. Copy and paste [jersey-cls-queues.yml](./jersey-cls-queues.yml) into your widgets directory
3. In the main glance config, add the following under any other the widgets sections like so:

```yaml
widgets:
  - $include: widgets/jersey-cls-queues.yml
```

## Configuration
### Change Refresh Frequency
Edit the `cache` key. Example values: `1m` (one minute), `10m` (10 minutes)

## Data Attribution
The data comes from the Government of Jersey. (Specifically [this](https://sojpublicdata.blob.core.windows.net/cls/queues.json) endpoint)