## Docker Example
```bash
docker run \
-d \
--name=dockerhub-webhook-forwarder \
--restart=always \
-p 80:8080 \
--memory=200m \
jeggers/dockerhub-webhook-forwarder:latest \
--webhookevent.forward.rabbitmq.hosts=rabbitmq-host \
--webhookevent.forward.rabbitmq.username=dockerhub-webhook-forwarder \
--webhookevent.forward.rabbitmq.password=SNGqzegt675g74
```