# Plugin Report
This page allows you to report a plugin if it does not follow the [Community Guidelines](web_community-guidelines) or if there is a different issue present.

> Important: \
By creating a Plugin Report you agree to our [Community Guidelines](web_community-guidelines) and [Privacy Policy](web_privacy-policy)

All Reports can immediately be accessed thru the [Admin Control Panel's Plugin Section](web_acp_plugins).
More info on this matter can also be found on the corresponding wiki page. 

The different report types can be specified in the webserver's `configuration.py` file as a python list under the `plugin_report_types` variable.

```diff
@@ Reports are not Anonymous! Your username will be exposed to the admins. @@
```

---
`Route: /plugins/<plugin uuid>/report`