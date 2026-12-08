# OS-2 Project — Herfa (DEPI 2026)

مشروع مادة **Operating Systems 2** — تطبيق Herfa الكامل (Frontend + Backend) مع تنفيذ مطلوب **Docker** و **Kubernetes**.

---

## 📦 محتويات المستودع (Repository)

| المجلد | الوصف |
|---|---|
| `Herfa-Next/` | الواجهة الأمامية — Next.js 15 + React 19 + Tailwind + DaisyUI (App Router) |
| `Herfa-back/` | الواجهة الخلفية — ASP.NET Core 8 Web API + EF Core + SQL Server + JWT + SignalR |
| `k8s/` | ملف Kubernetes: Deployments + Services (3 Replicas لكل خدمة) |
| `OS-2-Project-Report.docx` | تقرير المشروع التفصيلي (Word) |

> ملاحظة: تم حذف مجلد `docker-webapp` (التطبيق البسيط القديم) واستبداله بـ Dockerfiles حقيقية لكل من الفرونت والباك.

---

## 🐳 Docker

تم عمل **Dockerfile منفصل للفرونت** و **Dockerfile منفصل للباك**، وكل واحد Multi-stage build على قاعدة **Alpine** (خفيفة).

### 1) Backend Dockerfile (`Herfa-back/Dockerfile`)

- **Stage 1 (build):** `mcr.microsoft.com/dotnet/sdk:8.0-alpine` → `dotnet restore` ثم `dotnet publish -c Release`
- **Stage 2 (runtime):** `mcr.microsoft.com/dotnet/aspnet:8.0-alpine` + تثبيت `icu-libs` (مطلوب لـ SqlClient على Alpine) → تشغيل `dotnet Herfa-back.dll`
- **Port:** `8080`

```bash
cd Herfa-back
docker build -t herfa-backend:1.0 .
docker run -d --name herfa-backend -p 8081:8080 herfa-backend:1.0
```

التحقق: `http://localhost:8081/swagger/index.html` (في بيئة Development) — التطبيق يستمع على المنفذ 8080 ويعيد استجابات HTTP.

### 2) Frontend Dockerfile (`Herfa-Next/Dockerfile`)

- **Stage 1 (build):** `node:22-alpine` → `npm ci` ثم `npm run build` (Next.js production build)
- **Stage 2 (runtime):** `node:22-alpine` → نسخ `.next` + `node_modules` + `public` وتشغيل `npm run start`
- **Port:** `3000`

```bash
cd Herfa-Next
docker build -t herfa-frontend:1.0 .
docker run -d --name herfa-frontend -p 3000:3000 herfa-frontend:1.0
```

التحقق: افتح **http://localhost:3000** (الصفحة الرئيسية تظهر بعنوان Herfa).

### Docker Hub Images

| Image | Link |
|---|---|
| Frontend | https://hub.docker.com/r/yousef1224/herfa-frontend |
| Backend | https://hub.docker.com/r/yousef1224/herfa-backend |

```bash
docker pull yousef1224/herfa-frontend:1.0
docker pull yousef1224/herfa-backend:1.0
```

### أوامر مفيدة

```bash
docker images                        # عرض الصور
docker ps                            # الحاويات الشغالة
docker logs herfa-frontend           # لوجات الفرونت
docker logs herfa-backend            # لوجات الباك
docker stop herfa-frontend herfa-backend
docker rm herfa-frontend herfa-backend
```

---

## ☸️ Kubernetes

ملف واحد: `k8s/deployment.yaml` يحتوي على:
- **Deployment** للفرونت بـ **3 Replicas** + Service (LoadBalancer على 3000)
- **Deployment** للباك بـ **3 Replicas** + Service (LoadBalancer على 8080)

### النشر

```bash
kubectl apply -f k8s/deployment.yaml
```

### التحقق من الـ 3 Pods لكل خدمة

```bash
kubectl get pods -l app=herfa-frontend
kubectl get pods -l app=herfa-backend
kubectl get deployments
kubectl get services
```

المتوقع: كل Deployment يظهر `3/3` والـ Pods بحالة `Running`.

### الوصول للتطبيق

```bash
kubectl port-forward service/herfa-frontend-service 3000:3000
kubectl port-forward service/herfa-backend-service 8081:8080
```

ثم افتح: `http://localhost:3000` (Frontend) و `http://localhost:8081/swagger` (Backend).

### لوجات وحذف الموارد

```bash
kubectl logs -l app=herfa-frontend --tail=20
kubectl logs -l app=herfa-backend --tail=20
kubectl delete -f k8s/deployment.yaml
```

---

## 🛠️ تشغيل المشروع محلياً (بدون Docker)

### Backend (.NET 8)

```bash
cd Herfa-back
dotnet restore
dotnet run
```

### Frontend (Next.js 15)

```bash
cd Herfa-Next
npm install
npm run dev
```

- Frontend: `http://localhost:3000`
- Backend: حسب `launchSettings.json` (HTTP/HTTPS) + Swagger في بيئة Development

> ملاحظة: الفرونت يستخدم `baseURL: /api` مع rewrites في `next.config.js`، وإعدادات الباك في `Herfa-back/appsettings.json`.

---

## 📋 Deliverables (المطلوب تسليمه)

- [x] **Dockerfile للفرونت** → `Herfa-Next/Dockerfile` (+ `.dockerignore`)
- [x] **Dockerfile للباك** → `Herfa-back/Dockerfile` (+ `.dockerignore`)
- [x] **Docker Hub Image (Frontend)** → https://hub.docker.com/r/yousef1224/herfa-frontend
- [x] **Docker Hub Image (Backend)** → https://hub.docker.com/r/yousef1224/herfa-backend
- [x] **Deployment YAML** → `k8s/deployment.yaml` (3 Replicas لكل خدمة)
- [x] **GitHub Repository** → https://github.com/yousef-sheha12/OS-Project

---

## 👥 تقسيم الشغل بين 4 أعضاء (تقسيم أدوار — بدون تقسيم الـ Stack)

> تم تقسيم الشغل بالأدوار مش بالفرونت/باك، بحيث كل عضو يشتغل على نفس المخرجات المطلوبة.

| العضو | الدور / المهمة |
|---|---|
| **عضو 1** | تجهيز Dockerfile للفرونت (Next.js/Alpine) و Dockerfile للباك (.NET/Alpine) والتأكد من الـ multi-stage build |
| **عضو 2** | بناء الصور (Build) وتشغيل الـ Containers محلياً والتحقق منها ثم Push على Docker Hub |
| **عضو 3** | كتابة `k8s/deployment.yaml` (3 Replicas لكل خدمة) وتشغيله على الـ cluster والتحقق من الـ Pods |
| **عضو 4** | تجهيز GitHub repo (فرونت + باك + Docker + K8s) وكتابة التوثيق (README + تقرير Word) |

---

## 📄 التوثيق

ملف التقرير الكامل بالشرح التفصيلي: **`OS-2-Project-Report.docx`**
