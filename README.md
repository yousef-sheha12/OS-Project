# OS-2 Project — Herfa (DEPI 2026)

مشروع مادة **Operating Systems 2** — يشمل تطبيق ويب كامل (Frontend + Backend) مع تنفيذ مطلوب
**Docker** و **Kubernetes**.

---

## 📦 محتويات المستودع (Repository)

| المجلد           | الوصف                                                                 |
| ---------------- | --------------------------------------------------------------------- |
| `Herfa-Next/`    | الواجهة الأمامية — Next.js 15 + React 19 + Tailwind + DaisyUI         |
| `Herfa-back/`    | الواجهة الخلفية — ASP.NET Core 8 Web API + Entity Framework + SignalR |
| `docker-webapp/` | تطبيق الويب البسيط + Dockerfile المطلوب في المهمة                     |
| `k8s/`           | ملفات Kubernetes: Deployment (3 Replicas) + Service                   |

---

## 🐳 Docker

### بناء الصورة (Image)

```bash
cd docker-webapp
docker build -t herfa-web:1.0 .
```

### تشغيل الحاوية (Container)

```bash
docker run -d --name herfa-test -p 8080:80 herfa-web:1.0
```

ثم افتح: **http://localhost:8080**

### Dockerfile

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### 🔗 Docker Hub Image

**https://hub.docker.com/r/yousef1224/herfa-web**

```bash
docker pull yousef1224/herfa-web:1.0
```

---

## ☸️ Kubernetes

### نشر التطبيق (Deployment) — 3 Replicas

```bash
kubectl apply -f k8s/deployment.yaml
```

### التحقق من تشغيل الـ 3 Pods

```bash
kubectl get pods -l app=herfa-web
kubectl get deployment herfa-web-deployment
```

المخرجات المتوقعة: **3/3 Pods** بحالة `Running`.

### الوصول للتطبيق

```bash
kubectl port-forward service/herfa-web-service 8090:80
```

ثم افتح: **http://localhost:8090**

### عرض كلام الدقيقة (Logs) وحذف الموارد

```bash
kubectl logs -l app=herfa-web --tail=20
kubectl delete -f k8s/deployment.yaml
```

---

## 🛠️ تشغيل المشروع الكامل (Full Stack)

### Backend (.NET 8)

```bash
cd Herfa-back
dotnet restore
dotnet run
```

المنفذ الافتراضي: `http://localhost:5000` / `https://localhost:5001`

### Frontend (Next.js 15)

```bash
cd Herfa-Next
npm install
npm run dev
```

المنفذ: `http://localhost:3000`

> ملاحظة: الإعدادات محفوظة في `Herfa-Next/.env.local` و `Herfa-back/appsettings.json`

---

## 📋 Deliverables (المطلوب تسليمه)

- [x] **Dockerfile** → `docker-webapp/Dockerfile`
- [x] **Docker Hub Image Link** → https://hub.docker.com/r/yousef1224/herfa-web
- [x] **Deployment YAML** → `k8s/deployment.yaml` (3 Replicas)
- [x] **GitHub Repository** → هذا المستودع

---

## 👥 تقسيم الشغل بين 4 أعضاء

| العضو     | المهمة                                                           |
| --------- | ---------------------------------------------------------------- |
| **عضو 1** | تطوير الـ Web Application البسيط وكتابة ملف `Dockerfile`         |
| **عضو 2** | بناء الصورة (Build) وتشغيلها والتحقق منها + الرفع على Docker Hub |
| **عضو 3** | كتابة ملف `k8s/deployment.yaml` وتشغيل الـ 3 Pods والتحقق منها   |
| **عضو 4** | تجهيز المستودع على GitHub وكتابة التوثيق (README + تقرير Word)   |

---

## 📄 التوثيق

ملف التقرير الكامل بالشرح التفصيلي: **`OS-2-Project-Report.docx`**
