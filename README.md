# Практика 15 — запуск GitOps-стенда

Заготовка Deployment начинает с состояния из задания: две реплики версии `1.0.0`. Service и Application уже описаны; в `argocd/application.yml` замените владельца GitHub. Application использует auto-sync и self-heal, а prune выключен.

Перед каждой командой kubectl проверить контекст:

```bash
kubectl config current-context
kubectl get nodes
kubectl -n devops-demo apply --dry-run=server -f k8s/
kubectl -n devops-demo apply -f k8s/
kubectl -n devops-demo rollout status deployment/demo-web --timeout=180s
kubectl -n devops-demo get deploy,rs,pods,svc
kubectl -n devops-demo get endpointslice -l kubernetes.io/service-name=demo-web
```

Для последовательности из задания сначала создайте и отправьте в репозиторий два объекта `k8s/` при `APP_VERSION=1.0.0`. Затем отдельным коммитом измените только версию на `1.1.0`, дождитесь `Synced/Healthy`, новых Pod и HTTP-ответа. Убедитесь в self-heal отдельным ручным масштабированием Deployment до одной реплики: Argo CD должен вернуть две без изменения SHA в Git.

Для самостоятельной части измените образ на заведомо неверный `nginx:devops-nonexistent-15`, отправьте коммит, зафиксируйте `ErrImagePull`/`ImagePullBackOff` и статус Argo CD, затем восстановите через `git revert` и дождитесь `Synced/Healthy`. В отчёт внесите реальные SHA, имена Pod, команды, выводы и скриншоты. Namespace создаётся отдельно; после подключения Application Deployment и Service вручную не применяются.
