# -------------------------------
# 1. Persistent Volume (PV)
# -------------------------------
apiVersion: v1
kind: PersistentVolume
metadata:
  name: node-js-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /data/node-js

---
# -------------------------------
# 2. Persistent Volume Claim (PVC)
# -------------------------------
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: node-js-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi

---
# -------------------------------
# 3. Deployment
# -------------------------------
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nodejs-deployment
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nodejs
  template:
    metadata:
      labels:
        app: nodejs
    spec:
      containers:
      - name: nodejs-container
        image: <your-dockerhub-username>/node-js-sample:1.0
        ports:
        - containerPort: 5000
        volumeMounts:
        - name: node-storage
          mountPath: /usr/src/app/data
      volumes:
      - name: node-storage
        persistentVolumeClaim:
          claimName: node-js-pvc

---
# -------------------------------
# 4. Service (NodePort)
# -------------------------------
apiVersion: v1
kind: Service
metadata:
  name: nodeapp-service
spec:
  type: NodePort
  selector:
    app: nodejs
  ports:
    - port: 5000
      targetPort: 5000
      nodePort: 30007

---
# -------------------------------
# 5. Network Policy
# -------------------------------
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-specific
spec:
  podSelector:
    matchLabels:
      app: nodejs
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          access: allowed
      
