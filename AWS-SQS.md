## Policy
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "sqs:GetQueueUrl",
                "sqs:SendMessage"
            ],
            "Resource": "arn:aws:sqs:eu-central-1:xxxxxxxx:dockerhub-webhook-events"
        }
    ]
}
```

## Docker Example
```bash
docker run \
-d \
--name=dockerhub-webhook-forwarder \
--restart=always \
-p 80:8080 \
--memory=200m \
jeggers/dockerhub-webhook-forwarder:0.6.4-RELEASE \
--request.token=SGgnlkwnk3h4bzu3hb4z \
--webhookevent.forward.awssqs.access-key=AKIAI7G4LXOXXXXXXXXX \
--webhookevent.forward.awssqs.secret-key=gSncr3r5IgdpRZgXXXXXXXXXXXXxKnKaxhfTC \
--webhookevent.forward.awssqs.region=eu-central-1 \
--webhookevent.forward.awssqs.queues.original=dockerhub-webhook-events
```