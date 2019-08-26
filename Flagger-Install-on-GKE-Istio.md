## Cloud LB คืออะไร
   cloud load balancer
## Ingress Gateway คืออะไร
## cert-manager คืออะไร
   cert-manager is a native Kubernetes certificate management controller

## letsencrypt.org คืออะไร

## flagger คืออะไร
   Flagger is a progressive delivery Kubernetes operator
## Cloud DNS
   Domain Name System 

## Istio telemetry

##  การติดตั้งบน GKE
### Set the default compute region and zone:
```
 gcloud config set compute/region asia-east2
 gcloud config set compute/zone asia-east2-c
```
### Enable the Kubernetes and Cloud DNS services for your project:
```
  gcloud services enable container.googleapis.com
  gcloud services enable dns.googleapis.com
```

### GKE cluster setup

Create a cluster with the Istio add-on:

```
K8S_VERSION=$(gcloud container get-server-config --format=json \
| jq -r '.validMasterVersions[0]')

gcloud beta container clusters create istio \
--cluster-version=${K8S_VERSION} \
--zone=asia-east2-c \
--num-nodes=2 \
--machine-type=n1-highcpu-4 \
--preemptible \
--no-enable-cloud-logging \
--no-enable-cloud-monitoring \
--disk-size=30 \
--enable-autorepair \
--addons=HorizontalPodAutoscaling,Istio \
--istio-config=auth=MTLS_PERMISSIVE
```
The above command will create a default node pool consisting of two n1-highcpu-4 (vCPU: 4, RAM 3.60GB, DISK: 30GB) preemptible VMs. Preemptible VMs are up to 80% cheaper than regular instances and are terminated and replaced after a maximum of 24 hours.

### Set up credentials for kubectl:
```
gcloud container clusters get-credentials istio
```
### Create a cluster admin role binding:
```
kubectl create clusterrolebinding "cluster-admin-$(whoami)" \
--clusterrole=cluster-admin \
--user="$(gcloud config get-value core/account)"
```
### Validate your setup with:
ดูที่ cluster ของ istio
```
kubectl -n istio-system get svc
```















## อ้างอิง
   [Flagger](https://docs.flagger.app/)

   [Welcome to cert-manager’s documentation](https://docs.cert-manager.io/en/latest/)

   [มารู้จักแนวคิดของ Load Balancer](https://medium.com/ayuth/%E0%B8%A1%E0%B8%B2%E0%B8%A3%E0%B8%B9%E0%B9%89%E0%B8%88%E0%B8%B1%E0%B8%81-concept-%E0%B8%82%E0%B8%AD%E0%B8%87-load-balancer-%E0%B8%81%E0%B8%B1%E0%B8%99%E0%B9%80%E0%B8%96%E0%B8%AD%E0%B8%B0-2c5320d8b19a)

   [ทำความรู้จักกับ Let's Encrypt (เล็ทซ เอนคลิปต์) ใบรับรองความปลอดภัยของเว็บไซต์แบบฟรี](https://www.mindphp.com/%E0%B8%84%E0%B8%B9%E0%B9%88%E0%B8%A1%E0%B8%B7%E0%B8%AD/73%E0%B8%84%E0%B8%B7%E0%B8%AD%E0%B8%AD%E0%B8%B0%E0%B9%84%E0%B8%A3/4743-what-is-lets-encrypt.html)

   [เพิ่มประสิทธิภาพเว็บและอีเมลด้วย CLOUD DNS](https://www.mailmaster.co.th/blog/detail/%E0%B9%80%E0%B8%9E%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%9B%E0%B8%A3%E0%B8%B0%E0%B8%AA%E0%B8%B4%E0%B8%97%E0%B8%98%E0%B8%B4%E0%B8%A0%E0%B8%B2%E0%B8%9E%E0%B9%80%E0%B8%A7%E0%B9%87%E0%B8%9A%E0%B9%81%E0%B8%A5%E0%B8%B0%E0%B8%AD%E0%B8%B5%E0%B9%80%E0%B8%A1%E0%B8%A5%E0%B8%94%E0%B9%89%E0%B8%A7%E0%B8%A2-cloud-dns)


[Exploring Istio telemetry and observability](https://banzaicloud.com/blog/istio-telemetry/)