# Flagger Install on GKE Istio
![](https://github.com/nitikornchumnankul/E-COMMERCE-AND-CANARY-DEPLOYMENT/blob/master/Resource/flagger-gke-istio.png)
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

###  Cloud DNS setup

You will need an internet domain and access to the registrar to change the name servers to Google Cloud DNS.
Create a managed zone named istio in Cloud DNS (replace KTL.com with your domain):
```
gcloud dns managed-zones create \
--dns-name="KTL.com" \
--description="Istio zone" "istio"
```
### Look up your zone's name servers:
```
gcloud dns managed-zones describe istio

````

Update your registrar's name server records with the records returned by the above command.
Wait for the name servers to change (replace example.com with your domain):
```
watch dig +short NS example.com
```

Create a static IP address named istio-gateway using the Istio ingress IP:
```
export GATEWAY_IP=$(kubectl -n istio-system get svc/istio-ingressgateway -ojson \
| jq -r .status.loadBalancer.ingress[0].ip)

gcloud compute addresses create istio-gateway --addresses ${GATEWAY_IP} --region asia-east2

```
Create the following DNS records:
```
DOMAIN="KTL.com"

gcloud dns record-sets transaction start --zone=istio

gcloud dns record-sets transaction add --zone=istio \
--name="${DOMAIN}" --ttl=300 --type=A ${GATEWAY_IP}

gcloud dns record-sets transaction add --zone=istio \
--name="www.${DOMAIN}" --ttl=300 --type=A ${GATEWAY_IP}

gcloud dns record-sets transaction add --zone=istio \
--name="*.${DOMAIN}" --ttl=300 --type=A ${GATEWAY_IP}

gcloud dns record-sets transaction execute --zone istio
```
Verify that the wildcard DNS is working :
```
watch host KTL.com
```

##  Install Helm

### Install the Helm command-line tool:
```
brew install kubernetes-helm
```
### Create a service account and a cluster role binding for Tiller:
```
kubectl -n kube-system create sa tiller

kubectl create clusterrolebinding tiller-cluster-rule \
--clusterrole=cluster-admin \
--serviceaccount=kube-system:tiller
```
### Deploy Tiller in the kube-system namespace:
```
helm init --service-account tiller
```
You should consider using SSL between Helm and Tiller, for more information on securing your Helm installation see [docs.helm.sh.](https://helm.sh/docs/using_helm/#securing-your-helm-installation)

### Install cert-manager
Jetstack's [cert-manager](https://github.com/jetstack/cert-manager) is a Kubernetes operator that automatically creates and manages TLS certs issued by Let’s Encrypt.
You'll be using cert-manager to provision a wildcard certificate for the Istio ingress gateway.
Install cert-manager's CRDs:
```
CERT_REPO=https://raw.githubusercontent.com/jetstack/cert-manager
kubectl apply -f ${CERT_REPO}/release-0.7/deploy/manifests/00-crds.yaml
```
Create the cert-manager namespace and disable resource validation:
```
kubectl create namespace cert-manager

kubectl label namespace cert-manager certmanager.k8s.io/disable-validation=true
```
## Istio Gateway TLS setup
![](https://github.com/nitikornchumnankul/E-COMMERCE-AND-CANARY-DEPLOYMENT/blob/master/Resource/istio-cert-manager-gke.png)

### Create a generic Istio Gateway to expose services outside the mesh on HTTPS:
```
REPO=https://raw.githubusercontent.com/weaveworks/flagger/master

kubectl apply -f ${REPO}/artifacts/gke/istio-gateway.yaml
```
### Create a service account with Cloud DNS admin role (replace my-gcp-project with your project ID):

GCP_PROJECT=your-first-cluster-1

gcloud iam service-accounts create dns-admin \
--display-name=dns-admin \
--project=${GCP_PROJECT}

gcloud iam service-accounts keys create ./gcp-dns-admin.json \
--iam-account=dns-admin@${GCP_PROJECT}.iam.gserviceaccount.com \
--project=${GCP_PROJECT}

gcloud projects add-iam-policy-binding ${GCP_PROJECT} \
--member=serviceAccount:dns-admin@${GCP_PROJECT}.iam.gserviceaccount.com \
--role=roles/dns.admin
















## อ้างอิง
   [Flagger](https://docs.flagger.app/)

   [Welcome to cert-manager’s documentation](https://docs.cert-manager.io/en/latest/)

   [มารู้จักแนวคิดของ Load Balancer](https://medium.com/ayuth/%E0%B8%A1%E0%B8%B2%E0%B8%A3%E0%B8%B9%E0%B9%89%E0%B8%88%E0%B8%B1%E0%B8%81-concept-%E0%B8%82%E0%B8%AD%E0%B8%87-load-balancer-%E0%B8%81%E0%B8%B1%E0%B8%99%E0%B9%80%E0%B8%96%E0%B8%AD%E0%B8%B0-2c5320d8b19a)

   [ทำความรู้จักกับ Let's Encrypt (เล็ทซ เอนคลิปต์) ใบรับรองความปลอดภัยของเว็บไซต์แบบฟรี](https://www.mindphp.com/%E0%B8%84%E0%B8%B9%E0%B9%88%E0%B8%A1%E0%B8%B7%E0%B8%AD/73%E0%B8%84%E0%B8%B7%E0%B8%AD%E0%B8%AD%E0%B8%B0%E0%B9%84%E0%B8%A3/4743-what-is-lets-encrypt.html)

   [เพิ่มประสิทธิภาพเว็บและอีเมลด้วย CLOUD DNS](https://www.mailmaster.co.th/blog/detail/%E0%B9%80%E0%B8%9E%E0%B8%B4%E0%B9%88%E0%B8%A1%E0%B8%9B%E0%B8%A3%E0%B8%B0%E0%B8%AA%E0%B8%B4%E0%B8%97%E0%B8%98%E0%B8%B4%E0%B8%A0%E0%B8%B2%E0%B8%9E%E0%B9%80%E0%B8%A7%E0%B9%87%E0%B8%9A%E0%B9%81%E0%B8%A5%E0%B8%B0%E0%B8%AD%E0%B8%B5%E0%B9%80%E0%B8%A1%E0%B8%A5%E0%B8%94%E0%B9%89%E0%B8%A7%E0%B8%A2-cloud-dns)

[Exploring Istio telemetry and observability](https://banzaicloud.com/blog/istio-telemetry/)

[install brew](https://docs.brew.sh/Homebrew-on-Linux)
