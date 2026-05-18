# Grafana Dashboard ID
- 14678
- 1860

# Running Kustomize monitoring
- kustomize build . --enable-helm | kubectl apply -f -

# Delete Kustomize monitoring
- kustomize build . --enable-helm | kubectl delete -f -

# Catatan
- Masukkan Dashboard Grafana ke Config 