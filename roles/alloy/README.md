# Puppeteers Grafana Alloy Role
This is a wrapper role around the [grafana.grafana.alloy](https://galaxy.ansible.com/ui/repo/published/grafana/grafana/content/role/alloy/) role.
The purpose of this, is to better manage alloy config and add some workarounds for our environment.

The official documentation for alloy configuration in the loki context can be found [here](https://grafana.com/docs/alloy/latest/reference/components/loki/loki.source.file/#lokisourcefile).

## Required Values and their defaults

```yaml
  puppeteers_grafana_alloy_loki_endpoint_url: http://loki.example.com:3100/loki/api/v1/push
  puppeteers_grafana_alloy_version: "1.22.0"
  puppeteers_grafana_alloy_manage_install: true
```
```
