<p align="center">
<a href="https://troubleshooting.tools/lookup/ip/"><img src="https://troubleshooting.tools/assets/img/troubleshooting.tools/gh_logo.png" height="200"></a>
</p>

# systemd status notifier

This bash script allows you to be notified via Email, Mattermost, PagerDuty, Slack and/or SMS (sipgate) when an enabled systemd service is in a failed condition.

<img src="https://github.com/disisto/systemd-status-notifier/raw/main/img/0_systemd-status-monitor.gif">

---

# Content

- [Supported services](#supported-services)
- [Requirements](#requirements)
- [Installation](#installation)
  - [Download](#download)
  - [Access and ownership permissions](#access-and-ownership-permissions)
  - [Create a systemd service](#create-a-systemd-service)
  - [Optional: Cron job](#optional-cron-job)
- [Script adaptation](#script-adaptation)
  - [Select the systemd services to monitor](#select-the-systemd-services-to-monitor)
  - [Select the channel for notifications](#select-the-channel-for-notifications)
- [Channel configuration](#channel-configuration)
  - [Email notifications](#email-notifications)
  - [Mattermost notifications](#mattermost-notifications)
  - [PagerDuty notifications](#pagerduty-notifications)
  - [sipgate SMS notifications](#sipgate-sms-notifications)
  - [Slack notifications](#slack-notifications)

---

## Supported services

| Service | Method |
| --- | --- |
| Email | MTA |
| Mattermost | API |
| PagerDuty | API |
| sipgate (SMS) | API |
| Slack | API |

---

## Requirements

- Linux OS with systemd
  
- For Email notifications: Mail Transfer Agent (MTA) like `postfix`
  
- For Mattermost/sipgate/Slack notifications: `cURL`
  
- For PagerDuty API v2 notifications: `pdagent`
  

---

## Installation

This guide is based on the setup on Debian. Depending on the Linux distribution, certain deviations may occur.

### Download

Download the script to the `/bin` folder...

```shell
cd /bin
```

```shell
sudo systemd-status-notifier.sh
```

### Access and ownership permissions

...and set the correct access and ownership permissions

```shell
sudo chmod +x systemd-status-notifier.sh
```

```shell
sudo chown root:root systemd-status-notifier.sh
```

### Create a systemd service

Set up a systemd service for the script.

```shell
sudo nano /etc/systemd/system/systemd-status-notifier@.service
```

```bash
[Unit]
Description=systemd status notifier
After=network.target
Documentation=https://github.com/disisto/systemd-status-notifier

[Service]
Type=simple
ExecStart=/bin/systemd-status-notifier.sh
```

Add the following string to each service you want to monitor. This will allow you to be notified as soon as the service changes to the faulty state.

Add the string in the `Unit` section right after the service `description`.

```bash
[Unit]
Description=...
OnFailure=systemd-status-notifier@%n.service

...
```

```shell
sudo systemctl daemon-reload
```

### Optional: Cron job

Set up a cron job to check the status at regular intervals. In this example the interval is set to 15min. Adjust the interval according to your needs.

```shell
crontab -e
```

```bash
*/15 * * * * /bin/systemd-status-notifier.sh
```

sudo systemctl enable systemd-status-notifier\@.service

---

## Script adaptation

### Select the systemd services to monitor

In line 40 you have the option to select which systemd services you want to be informed about.

You can select "all", then you will be informed about all enabled systemd services.

```bash
40   SYSTEMD_SERVICES=(all)
```

If the full list contains some services you want to exclude, add the service in question after the "all" tag.

```bash
40   SYSTEMD_SERVICES=(all postgresql nodeexporter)
```

^^ *(Add "all", **exclude** postgresql nodeexporter)*

Alternatively, you can select one or more services you want to be notified about by simply listing them by name.

```bash
40   SYSTEMD_SERVICES=(apache2 postfix mariadb)
```

^^ *(**Include only** apache2 postfix mariadb)*

:information_source: Separate multiple entries with a space between them and without the .service extension.

---

### Select the channel for notifications

In line 44 you can define which channel you want to be informed about in case of a stopped or failed status.

You can choose between `email`, `mattermost`, `paderduty`, `slack` and `sipgate` and combine them as you like.

:information_source: `paderduty` is intended for communication via the PagerDuty API v2. If you prefer to trigger PagerDuty via email, omit `paderduty` from the listing.

```bash
44   MESSAGING_SERVICES=(paderduty)
```

```bash
44   MESSAGING_SERVICES=(email slack)
```

```bash
44   MESSAGING_SERVICES=(email mattermost sipgate)
```

:information_source: Separate multiple entries with a space between them.

---

## Channel configuration

### Email notifications

In order to receive Email notifications a Mail Transfer Agent (MTA) is necessary. After setup, a sender and one or more recipient addresses must be specified in the script.

Enter a sender address in line 47.

```bash
47   EMAIL_SENDER=(noreply@troubleshooting.tools)
```

Enter one or more recipient addresses in line 50

```bash
50   EMAIL_RECIPIENTS=(admin_1@troubleshooting.tools admin_2@troubleshooting.tools)
```

:information_source: Separate multiple entries with a space between them.

Depending on which MTA is used, the path in **line 281** may have to be adjusted. The current script has been tested with `postfix`.

---

### Mattermost notifications

To receive Mattermost notifications, you need to set up an incoming webhook.

The script expects the variable `MATTERMOST_WEBHOOK_URL` followed by the token in the following notation:

```bash
MATTERMOST_WEBHOOK_URL=https://mattermost.troubleshooting.tools/hooks/xx0xx0xxxxxxxxxxxxxx0xx0xx
```

:warning: During the setup phase, you can temporarily store the service key in the script itself. The corresponding entry is located starting at line 60. For productive use, you should remove the string from the script and store the token in local secret storage.

---

### PagerDuty notifications

To receive PagerDuty notifications, you need to set up the 'Events API V2' integration to an existing PagerDuty service to get a service key.

The script expects the variable `PD_SERVICE_KEY` followed by the token in the following notation:

```bash
PD_SERVICE_KEY=0x00x000xx00000xx000x00000xx0x00
```

:warning: During the setup phase, you can temporarily store the service key in the script itself. The corresponding entry is located starting at line 60. For productive use, you should remove the string from the script and store the token in local secret storage.

---

### sipgate SMS notifications

To receive sipgate SMS notifications, you need to set up

- Personal Access Token which consits of an `token` and `tokenid`
  
- `smsId`, which is the ID to your mobile number
  

Enter the `smsId` address in line 53.

```bash
47   SIPGATE_SMSID=(s0)
```

Enter the recipients phone number in line 56.

```bash
47   SIPGATE_RECIPIENT=(+4900000000000)
```

:information_source: International writing:

- beginning with a + sign
- International prefix without leading zeros
- SMS capable mobile number

The script expects the variable `SIPGATE_TOKEN` followed by the Personal Access Token in the following notation:

```bash
SIPGATE_TOKEN=token-XXX00X:0000xx0x-xxx0-0x00-x0xx-00000x0xxx0x
```

Logical structure: &nbsp; `token`:`tokenid` (token + colon + tokenid)

:warning: During the setup phase, you can temporarily store the service key in the script itself. The corresponding entry is located starting at line 60. For productive use, you should remove the string from the script and store the token in local secret storage.

---

### Slack notifications

To receive Slack notifications, you need to set up an incoming webhook.

The script expects the variable `SLACK_WEBHOOK_URL` followed by the token in the following notation:

```bash
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/X00XX0X0XXX/X00XXX00XXX/XXxxxxxxXxx0xxXxXX0X0xXX
```

:warning: During the setup phase, you can temporarily store the service key in the script itself. The corresponding entry is located starting at line 60. For productive use, you should remove the string from the script and store the token in local secret storage.

---

This project is not affiliated with <a href="https://mattermost.com/">Matterhost</a>, <a href="https://www.pagerduty.com/">PagerDuty</a>, <a href="https://www.sipgate.de/">sipgate</a> and/or <a href="https://www.sipgate.de/">Slack</a><br>All mentioned trademarks are the property of their respective owners.