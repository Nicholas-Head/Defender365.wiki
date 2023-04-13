## Introduction
This code enables you to quickly deploy an inbound spam rule on Defender 365 for a single domian

## Code
https://github.com/Nicholas-Head/Defender365/blob/main/InboundSpamDeploy

## Code Breakdown
1. Creates a new hosted content filter policy with the name "Inbound Spam Policy" using the New-HostedContentFilterPolicy cmdlet.

2. Creates a new hosted content filter rule named "Inbound Spam Rule" using the New-HostedContentFilterRule cmdlet. This rule is associated with the "Inbound Spam Policy" policy created in step 1, and it filters inbound messages where the recipient domain is "contoso.com".

3. Sets the "Inbound Spam Rule" as the active filter rule using the Set-HostedContentFilterRule cmdlet.

4. Configures the "Inbound Spam Policy" policy using the Set-HostedContentFilterPolicy cmdlet. This involves setting various options for filtering incoming messages, such as:

* BulkSpamAction: The action to take on bulk spam messages, in this case, move them to the Junk Mail Folder (JMF).
* BulkThreshold: The minimum number of messages required to consider a message as bulk spam.
* IncreaseScoreWithBizOrInfoUrls: Whether to increase the message's spam score for messages containing links to business or information URLs.
* IncreaseScoreWithImageLinks: Whether to increase the message's spam score for messages containing image links.
* IncreaseScoreWithNumericIps: Whether to increase the message's spam score for messages containing numeric IPs.
* IncreaseScoreWithRedirectToOtherPort: Whether to increase the message's spam score for messages containing redirects to other ports.
* MarkAsSpamEmptyMessages: Whether to mark empty messages as spam.
* MarkAsSpamJavaScriptInHtml: Whether to mark messages containing JavaScript in HTML as spam.
* MarkAsSpamObjectTagsInHtml: Whether to mark messages containing object tags in HTML as spam.
* MarkAsSpamFramesInHtml: Whether to mark messages containing frames in HTML as spam.
* MarkAsSpamEmbedTagsInHtml: Whether to mark messages containing embed tags in HTML as spam.
* MarkAsSpamFormTagsInHtml: Whether to mark messages containing form tags in HTML as spam.
* MarkAsSpamWebBugsInHtml: Whether to mark messages containing web bugs in HTML as spam.
* MarkAsSpamSensitiveWordList: Whether to mark messages containing words from a sensitive word list as spam.
* MarkAsSpamSpfRecordHardFail: Whether to mark messages that fail SPF record checks as spam.
* MarkAsSpamFromAddressAuthFail: Whether to mark messages that fail From address authentication as spam.
* MarkAsSpamNdrBackscatter: Whether to mark non-delivery report (NDR) backscatter messages as spam.
* TestModeAction: The action to take when messages are marked as spam in test mode, in this case, do nothing (None).
* SpamAction: The action to take on spam messages, in this case, move them to the JMF.
* LanguageBlockList: The list of languages to block, in this case, Chinese (Simplified) and Russian.
* EnableLanguageBlockList: Whether to enable blocking of the languages in the LanguageBlockList.
* HighConfidenceSpamAction: The action to take on high-confidence spam messages, in this case, quarantine them.
* HighConfidenceSpamQuarantineTag: The tag to add to high-confidence spam messages that are quarantined.
* PhishSpamAction: The action to take on phishing messages, in this case, quarantine them.
* PhishQuarantineTag: The tag to add to phishing messages that are quarantined.
* HighConfidencePhishAction: The action to take on high-confidence phishing messages