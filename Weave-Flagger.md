![](https://landscape.cncf.io/logos/weave-flagger.svg)

## CNCF Cloud Native Interactive Landscape 

อยู่ในโซน App Definition And Development และอยู่ในกลุ่มของ Continous Integration & Delivery
Weave Flagger จะเป็นเครื่องมือในการส่งเสริมการทำ Progressive delivery Kubernetes operator
กลยุทธ์ในการ Deployment ทำได้ทั้ง
Canary, A/B Testing and Blue/Green deployments


## Safer Release
ลดความเสี่ยงของการเริ่มต้นซอฟแวร์เวอร์ชั่นใหม่ใน Production โดยค่อยๆเปลี่ยน Traffic เป็นเวอร์ชั่นใหม่ ในขณะที่วัดเมทริก เช่น
HTTP/gRPC ร้องขออัตราความสำเร็จและเวลาแฝง

## Flexible Traffic Routing
เปลี่ยนเส้นทางและการจราจรระหว่างเวอร์ชั่นแอปที่ใช้บริการเช่น ISTIO, Linkerd หรือ AWS App Mesh ในกรณีที่จะทำ Services Mesh
แต่ถ้าไม่ได้ทำในระดับ services mesh สามารถเลือกใช้ Ingress controller เช่น NGINX หรือ Gloo
 
## Extensible Validation
นอกเหนือจากตรวจสอบการวัดในตัว คุณยังสามารถขยายการวิเคราะห์แอปพลิเคชั่นด้วยตัว Prometheus Custom 
และ webhook สำหรับ acceptance test,Load test,หรือ การกำหนดการตรวจสอบแบบอื่นๆ


