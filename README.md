# India voice agent prompts

Ready-to-use prompts for AI phone agents that call Indian customers: 18 calls, written in Hinglish the way people speak on the phone (and one in English, for NRI property buyers). Each has a first message, full instructions and the variables your system fills in, and switches to English when the caller does.

They come from the call scripts on [voice.miraiminds.co/scripts](https://voice.miraiminds.co/scripts), where each call is written out turn by turn, with the objections callers raise, a recording of the opener in our voices, and the opener again in a regional language (Marathi, Gujarati, Bengali, Tamil, Telugu, Kannada or Malayalam).

| Call | Language | Direction | Page |
| --- | --- | --- | --- |
| [Abandoned cart](prompts/abandoned-cart-call-script.md) | Hinglish + English | outbound | [script and audio](https://voice.miraiminds.co/scripts/abandoned-cart-call-script) |
| [Admission counselling](prompts/admission-counselling-call-script.md) | Hinglish + English | outbound | [script and audio](https://voice.miraiminds.co/scripts/admission-counselling-call-script) |
| [Appointment reminder](prompts/appointment-reminder-call-script.md) | Hinglish + English | outbound | [script and audio](https://voice.miraiminds.co/scripts/appointment-reminder-call-script) |
| [COD confirmation](prompts/cod-confirmation-call-script.md) | Hinglish + English | outbound | [script and audio](https://voice.miraiminds.co/scripts/cod-confirmation-call-script) |
| [Customer feedback](prompts/customer-feedback-call-script.md) | Hinglish + English | outbound | [script and audio](https://voice.miraiminds.co/scripts/customer-feedback-call-script) |
| [EMI collection](prompts/emi-collection-call-script.md) | Hinglish + English | outbound | [script and audio](https://voice.miraiminds.co/scripts/emi-collection-call-script) |
| [EMI reminder](prompts/emi-reminder-call-script.md) | Hinglish + English | outbound | [script and audio](https://voice.miraiminds.co/scripts/emi-reminder-call-script) |
| [Failed delivery (NDR)](prompts/ndr-call-script.md) | Hinglish + English | outbound | [script and audio](https://voice.miraiminds.co/scripts/ndr-call-script) |
| [Inbound receptionist](prompts/receptionist-call-script.md) | Hinglish + English | inbound | [script and audio](https://voice.miraiminds.co/scripts/receptionist-call-script) |
| [Insurance renewal](prompts/insurance-renewal-call-script.md) | Hinglish + English | outbound | [script and audio](https://voice.miraiminds.co/scripts/insurance-renewal-call-script) |
| [KYC follow-up](prompts/kyc-follow-up-call-script.md) | Hinglish + English | outbound | [script and audio](https://voice.miraiminds.co/scripts/kyc-follow-up-call-script) |
| [Loan and credit card leads](prompts/loan-telecalling-script.md) | Hinglish + English | outbound | [script and audio](https://voice.miraiminds.co/scripts/loan-telecalling-script) |
| [NRI property enquiry](prompts/nri-property-enquiry-call-script.md) | English + Hinglish | outbound | [script and audio](https://voice.miraiminds.co/scripts/nri-property-enquiry-call-script) |
| [Project launch invite](prompts/project-launch-eoi-call-script.md) | Hinglish + English | outbound | [script and audio](https://voice.miraiminds.co/scripts/project-launch-eoi-call-script) |
| [Real estate lead follow-up](prompts/real-estate-lead-follow-up-script.md) | Hinglish + English | outbound | [script and audio](https://voice.miraiminds.co/scripts/real-estate-lead-follow-up-script) |
| [Recruitment screening](prompts/recruitment-screening-call-script.md) | Hinglish + English | outbound | [script and audio](https://voice.miraiminds.co/scripts/recruitment-screening-call-script) |
| [Site visit confirmation](prompts/site-visit-confirmation-call-script.md) | Hinglish + English | outbound | [script and audio](https://voice.miraiminds.co/scripts/site-visit-confirmation-call-script) |
| [Vehicle service reminder](prompts/vehicle-service-reminder-script.md) | Hinglish + English | outbound | [script and audio](https://voice.miraiminds.co/scripts/vehicle-service-reminder-script) |

## How to use

- `prompts/<slug>.md` is the prompt to read and copy. `prompts/<slug>.json` is the same prompt as data: `first_message`, `instructions`, `variables` (with examples), `language`, `voice`, `direction`.
- Replace the sample business (every one is made up) with yours, and fill the `{{variables}}` from your CRM or CSV.
- The prompts follow how Indian callers talk: English words people use on calls stay in English letters, and numbers, prices and times are said as English words.
- They work on any voice agent platform that takes a first message and a system prompt. On Voice Infra, the "Use this script" button on each page opens the agent ready-made.

## Rules the prompts keep

Promotional calls in India go out from a 140-series number and are off from 9 pm to 10 am by default. Service and transactional calls follow the 1600 or 1601 series rules for your sector. Respect do-not-call requests on the call. A summary of the rules, with TRAI's own documents: [TRAI rules for AI calls in India](https://voice.miraiminds.co/guides/trai-rules-ai-calling-india). Not legal advice.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use, change and ship them, with credit to Mirai Minds and a link to this repository or [voice.miraiminds.co/scripts](https://voice.miraiminds.co/scripts).

Maintained by [Mirai Minds](https://github.com/MiraiMinds), makers of [Voice Infra](https://voice.miraiminds.co). Corrections and new calls are welcome as pull requests. Also see [Awesome Voice AI India](https://github.com/MiraiMinds/awesome-voice-ai-india) and the open [AI calling prices in India](https://github.com/MiraiMinds/india-ai-calling-prices) dataset.
