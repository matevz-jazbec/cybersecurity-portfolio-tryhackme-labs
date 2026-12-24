[← Back to the portfolio](../README.md)

# Phishing Analysis Fundamentals

## Objective

Use Mozilla Thunderbird and CyberChef to analyse suspicious emails, identify signs of impersonation, inspect message source code and reconstruct attachments.

## 1. The Email Address

The email address `peter@company.example` consists of the local part `peter`, the separator `@` and the domain `company.example`.

Attackers often use domains that closely resemble legitimate ones.

- `support@company.example` - the legitimate address in this example.
- `support@cornpany.example` - a lookalike address.

In the second address, the letters `rn` replace the letter `m`. The difference is easy to miss.

## 2. Email Delivery

Email clients such as Thunderbird and Outlook let users manage their email. Mail servers receive, forward and store messages.

![Peter sends a message from Thunderbird. His mail server queries DNS to find Ana's mail server and delivers the message to it. Ana checks her mailbox in Outlook.](./images/email-delivery.svg)

The sender's mail server queries DNS for the recipient domain's Mail Exchange (MX) records to find out which servers accept mail for that domain.

With IMAP, a message read on a phone also appears as read on a computer connected to the same mailbox. A POP3 client can be configured to delete messages from the server after downloading them, leaving other devices unable to retrieve them.

## 3. Email Headers

Email headers contain metadata about the sender, recipient, delivery route and authentication results.

In Thunderbird, View Message Source (`Ctrl + U`) displays the complete message, including headers omitted from the standard view.

| Header field | Information available to the analyst |
| --- | --- |
| `From` | The sender's display name and stated email address. |
| `To` | The listed recipient's email address. |
| `Reply-To` | The address to which replies are directed. |
| `Subject` | The subject line of the message. |
| `Date` | The stated date and time of sending. |
| `Received` | Details of the servers that handled the message. |
| `Return-Path` | The address for delivery failure notifications. |
| `X-Originating-IP` | The reported originating IP address, when present. |
| `Authentication-Results` | The results of email authentication checks. |

## 4. Email Body

An email body can contain plain text or content formatted using HyperText Markup Language (HTML).

Comparing the message displayed in Thunderbird with its HTML source revealed links, images and other embedded elements. Thunderbird blocked remote images to protect the recipient's privacy.

The message source was examined in the Mousepad text editor. It used Multipurpose Internet Mail Extensions (MIME) to represent the attachment's binary data as Base64-encoded text.

| MIME field | Purpose |
| --- | --- |
| `Content-Type` | Specifies the declared media type. |
| `Content-Disposition` | Identifies a message part as an attachment and may specify its filename. |
| `Content-Transfer-Encoding` | Specifies how the data was encoded for transmission. |

The first reconstructed Portable Document Format (PDF) file was smaller than the size recorded in its internal structure. This discrepancy helped identify missing Base64 data.

## 5. Types of Phishing

Phishing is a form of social engineering. Attackers deceive recipients into disclosing sensitive information, installing malware or granting unauthorised access to a system.

| Type | Characteristics |
| --- | --- |
| Spam | Unsolicited messages sent in bulk. |
| Malspam | Spam containing malicious content. |
| Phishing | Impersonation of a trusted person or organisation to deceive the recipient. |
| Spear phishing | An attack tailored to a specific person or organisation. |
| Whaling | Phishing aimed at senior executives. |
| Smishing | Phishing via text messages. |
| Vishing | Phishing via voice calls. |

Common warning signs include spoofed sender details, brand impersonation, pressure to act quickly, disguised links and suspicious attachments.

In the email examined in Thunderbird, the display name in the `From` field identified the organisation being impersonated. The domain in the sender's email address did not match that organisation.

The `X-Originating-IP` header provided the reported originating IP address. The message source also identified the mail server that generated the `Authentication-Results` header.

Defanging reduces the risk of accidentally opening a link when sharing suspicious indicators. For example, CyberChef's `Defang IP Addresses` operation converts `192.0.2.15` to `192[.]0[.]2[.]15`.

The message passed SPF, DKIM and DMARC checks for the sender's domain. Those checks did not establish that the sender represented the organisation named in the display name.

In a BEC attack, criminals can take over a legitimate business email account and use it to trick employees into authorising fraudulent transactions.

## 6. Practical Investigations

### Analysing suspicious emails

- Examined `.eml` files in Mozilla Thunderbird.
- Compared the displayed message with its HTML source.
- Inspected the email headers, sender details and reported originating IP address.
- Identified the organisation being impersonated.
- Compared the sender's display name with the domain in the email address.
- Reviewed the SPF, DKIM and DMARC authentication results.
- Used CyberChef to defang suspicious IP addresses for safe sharing.

### Reconstructing and examining an attachment

- Identified the attachment type and filename in the message source.
- Located the Base64-encoded attachment data.
- Reconstructed the attachment using CyberChef's `From Base64` operation.
- Compared the reconstructed file size with the size recorded in the document's internal structure.
- Traced the discrepancy to an incomplete copy of the encoded data and repeated the decoding using the full text.
- Verified that the reconstructed PDF matched the expected size, saved it and examined it in the lab.
