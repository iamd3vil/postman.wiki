Welcome to the postman wiki!

Postman can be downloaded from [here](https://github.com/iamd3vil/postman/releases)

### Installation:

1. You can untar the file using `tar -xzvf postman.tar.gz`.
2. Run `bin/postman start` to start the postman service
3. Postman has a lot of configuration options. Please check here on how to configure.

### Usage:

You can use Postman by either HTTP api or RabbitMQ.

#### HTTP API

##### Sending an email

URL: POST `/api/v1/send`

A json payload has to be sent for sending an email. Emails can be sent to a single email or multiple email at the same time.

Example payload:

```json
{
    "type": "email",
    "payload": {
        "to": ["iamd3vil@example.com"], 
        "subject": "Sample subject", 
        "text_body": "Sample text", 
        "html_body": ""
    }
}
```

###### Fields

| Name | Description | Possible values |
| :-: | :----------: | :-------------: |
| `type` | Type of notification | `email`
| `payload` | Contains a json payload consisting of data required for sending email | -
| `to` | Email id or list of email ids to send the email | `iamd3vil@example.com` or `["iamd3vil@example.com", "iamd3vil2@gmail.com"]`
| `subject` | Email subject | Any string
| `html_body` | Html body of email | Valid html
| `text_body` | Text body of email | Any string