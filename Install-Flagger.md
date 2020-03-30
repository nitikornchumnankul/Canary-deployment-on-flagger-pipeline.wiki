## ติดตั้ง Flagger
```
helm upgrade -i flagger flagger/flagger --namespace=istio-system 
--set crd.create=false 
--set metricsServer=http://prometheus.istio-system:9090 
--set slack.url=https://hooks.slack.com/services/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 
--set slack.channel=flagger 
--set slack.user=flagger
```

## ติดตั้ง flagger-grafana
```
helm upgrade flagger-grafana flagger/grafana --namespace=istio-system 
--set url=http://prometheus.istio-system:9090 
--set user=admin 
--set password=admin
```