## 📌Firebase 및 GoogleCloud Storage CDN 방식을 선택한 이유

### 1️⃣ Firebase Storage(GCS)를 선택한 이유
Firebase Storage는 Google Cloud Storage(GCS) 기반의 파일 저장 서비스로,
<br/>
백엔드 없이도 손쉽게 파일 업로드/다운로드 가능하다는 장점이 있음.

✅ Firebase Storage의 장점

📂 손쉬운 파일 저장 및 관리 → 업로드/다운로드 API 제공<br/>
🔐 보안 강화 가능 → Firebase Authentication + Storage Rules 적용<br/>
📡 URL 기반으로 파일 제공 → 다운로드 URL 생성 가능<br/>
📊 Google Cloud Storage(GCS) 기반 → 신뢰성과 확장성이 높음<br/><br/>
🔥 결론: Firebase Storage는 백엔드 없이도 파일을 쉽게 관리할 수 있기 때문에 선택함.

### 2️⃣ Cloud CDN을 추가한 이유
Firebase Storage만 사용하면, 이미지/파일을 제공할 때 GCS 원본 서버에서 직접 데이터를 제공해야 함.<br/>
이 경우 사용자에게 빠르게 제공되지 않으며, 트래픽이 많을 경우 속도가 느려질 수 있음!

그래서 Cloud CDN을 적용하여 캐싱 및 최적화를 진행!

✅ Cloud CDN의 장점

🚀 빠른 응답 속도 → 전 세계 CDN 노드에서 캐싱하여 제공<br/>
💰 비용 절감 → GCS에서 직접 가져오는 대신, 캐싱된 데이터를 활용해 트래픽 비용 절감<br/>
📍 글로벌 배포 가능 → 사용자와 가까운 위치에서 데이터를 제공<br/>
🔒 보안 및 접근 제어 가능 → Signed URL & Signed Cookies 적용 가능<br/><br/>
🔥 결론: Cloud CDN을 추가하면 Firebase Storage의 파일을 빠르고 효율적으로 제공할 수 있어서 선택함.<br/>

## 📌Firebase 이미지, 파일 저장 및 다운로드 URL 반환 로직
![image](https://github.com/user-attachments/assets/31a52a4e-1374-4150-9e25-46f41c76178a)


## 📌Firebase 화면
![image](https://github.com/user-attachments/assets/c77e6c9f-fbc4-484b-a27a-5a478bd113da)


## 📌Google Cloud Stoage CDN 연결
![image](https://github.com/user-attachments/assets/2ac2b84d-1218-4e62-8613-f6f7d43a2899)

 
![image](https://github.com/user-attachments/assets/8ac34118-d330-44e7-8f8a-e9f006000112)
