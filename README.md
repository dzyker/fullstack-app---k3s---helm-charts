Учебный проект был создан с целью практики деплоя и работы в кластере k8s.
Fullstack приложение (Frontend + Backend + DB) было обёрнуто в helm chart.
Я запускал приложние в k3s кластере (там встроенный ingress controller Traefic и балансировщик нагрузки).
Для запуска приложения вам необходимо будет создать собственный балансировщик нагрузки и ввести команды:
1. helm repo add dzyker-repo https://github.com/dzyker/helm-charts.git
2. helm repo update
3. helm install my-app dzyker-repo/Fullstack-HelmChart --set postgres.password="<Ваш пароль от базы данных>"
