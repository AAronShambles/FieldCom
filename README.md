# FieldCom
Android radio-based text communication application
connect your phone via USB or headphone jack and set your ideal settings in the app ie call sign and connection type.
follow the laws without proper license and knowledge this is not legal out of emergency circumstances.
this is beta please feel free to let me know what it needs and how it works.


FieldCom v0.8 (voice and data transmission)
A native Android radio text terminal inspired by the simplicity of JS8Call. Black background, green monospace lettering, persistent local call sign and last 200 log entries, one-line composer, Enter/SEND, RX/TX/WAIT status, audio interface selection, transmit gain and VOX lead-in. No internet permission or server. Designed for two-way audio interfaces on analog FM radios; Android 8.0+.
Status: Android Studio source project, not a compiled APK. 126 standalone Java checks passed (113 prior checks plus 13 speech transmit PCM checks). V0.7 was reported working by the user; this new Android build and radio transcription accuracy have not been verified. FieldCom is not JS8Call-compatible over the air. Reception requires the app to remain visible. No internet permission or server is added. Experimental serial mode is unchanged.
V0.8.1: send data or synthesized voice
•
Install over V0.7.3 using the same application ID and signing key. The installed Vosk models and preferences remain unchanged. Standard Vosk is recommended for reception if the high-accuracy model does not work on the device.
•
Type a message and select SEND DATA (existing protocol, encryption and optional receipts), or SEND VOICE (ordinary synthesized speech). Enter continues to send DATA. Voice mode works in the phone bench-test, wired headset and USB audio interface modes. Experimental CH340 serial voice TX is deliberately disabled; its radio compatibility remains unverified.
•
Voice transmission selects an installed English Android TTS voice advertised as not requiring a network connection; US English voices are preferred. No network voice fallback or direct TTS speaker playback is used. The first use may require installing voice data in Android Settings > Text-to-speech output (exact settings path varies by phone). Confirm operation in airplane mode. Vosk and TTS are separate engines; no additional Vosk model import is needed for voice TX.
•
The call sign is spoken using the phonetic alphabet, followed by the typed message. Speech is synthesized into a temporary private WAV file, converted to mono 48 kHz PCM, then sent by FieldCom's existing half-duplex audio worker. The temporary file is deleted after synthesis, failure or cancellation. Voice text remains in the ordinary local TX log, marked clear and unconfirmed. No voice transmission is encrypted or requests a digital delivery receipt. If encryption is enabled for data, the user must explicitly confirm clear voice transmission.
•
The existing TX audio level controls both modes. The existing VOX lead-in setting sends a short audible 1200 Hz tone before generated speech to help key VOX radios; set it to 0 for manual PTT. Use a properly wired two-way audio interface. For manual PTT, hold PTT before pressing SEND VOICE and release after TX ends. Synthesis can take a few seconds, and cancellation/failure leaves the draft intact. Use only authorized frequencies, power and modes. Radio delivery is not verified by a local TX log entry.
•
Test with Phone speaker/microphone mode and the radio disconnected, preferably in airplane mode after installing offline voice data. Then select the working radio connection and test with a second radio. RX transcription pauses during audio playback and resumes afterward. The data protocol, Vosk pipeline, serial control and receipt logic are not redesigned in this version. Android compilation, actual Android TTS output and radio hardware testing remain outstanding.
Standalone checks (Java 17):
javac -d test-out app/src/main/java/com/northman/fieldcom/{Modem,MessageCrypto,SerialPcm,VoicePcm,VoiceModel,RadioVoicePcm,RxMeter,VoiceStream,SpeechTxPcm}.java tests/*.java
java -cp test-out ModemTest
java -cp test-out CryptoTest
java -cp test-out com.northman.fieldcom.SerialPcmTest
java -cp test-out DeliveryTest
java -cp test-out com.northman.fieldcom.VoiceTest
java -cp test-out com.northman.fieldcom.RadioVoiceTest
java -cp test-out com.northman.fieldcom.VoiceStreamTest
java -cp test-out com.northman.fieldcom.SpeechTxPcmTest
The following sections describe prior versions for reference.
V0.7.3 voice recovery and replay
Install over V0.7.2 or V0.7.1 with the same application ID and signing key to retain settings, existing message history and the installed small model. Build with the same Android Studio/Gradle setup. Voice and model selection are in Settings. Existing digital packet formats, modem samples, receipt handling and experimental serial protocol are unchanged.
•
Standard English model: https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip (40 MB).
•
High accuracy English model: https://alphacephei.com/vosk/models/vosk-model-en-us-0.22-lgraph.zip (128 MB download; allow several hundred MB of free storage and additional RAM). Import the original ZIP, without extracting, using IMPORT ENGLISH MODEL ZIP. Both models can coexist. Select High accuracy in Settings and save. If performance is poor, select Standard instead. Recognition is offline; published accuracy results are not radio-specific.
•
Restores V0.7.1 continuous recognizer input and its original radio preprocessing. No additional external speech gate. Vosk determines endpoints; a 20-second forced result prevents indefinite waiting. The engine status shows processed audio seconds (FED), nonempty text results (TEXT), result windows (WINDOWS) and queue overruns (GAPS, if any). Try Standard first; if FED does not increase after ready, check audio routing and model status. Use High only once Standard works. Confidence below 0.75 is flagged, not corrected.
•
Optional original audio replay retains eight recent raw clips in RAM only, up to 20 seconds per clip, aligned with recognizer result windows (may include preceding silence). Audio is not saved to disk or uploaded. If a window has sustained input but no recognized words, an optional [No speech recognized] replay row is created. With replay disabled, empty results do not create rows. Transcript storage remains separate.
•
Tap PLAY ORIGINAL RX AUDIO on a voice row. Physically disconnect the radio and USB/wired audio interface, and turn off radio VOX before playback. Playback pauses FieldCom reception, uses the phone speaker only, and checks the actual audio route; do not reconnect the radio during replay. Reconnect after playback. Leaving the app cancels playback. Reception is unavailable during playback. Automatic TX/receipts cannot start while RX is paused. Recordings and transcripts may contain sensitive speech; enable recording only when authorized.
•
Initial radio test: Radio enhancement, sensitivity 90%, noise reduction 15–20%, digital tone suppression off. Adjust radio volume for peaks around -12 to -6 dBFS without clipping; compare Normal at the same volume. Have another station read a known sentence and compare the transcript with the raw clip. If raw audio is distorted, correct the radio/cable input level first. If raw audio is clear, try the high accuracy model. Do not rely on machine transcription alone for critical instructions, locations or numbers.
•
Software checks (not Android execution): run all commands below including VoiceStreamTest. The high-model import tests use synthetic ZIP fixtures; they do not execute Vosk or verify actual recognition. Android build, model loading, hardware routing and playback require device testing. The earlier sections describe historical behavior; V0.7.3 settings above supersede older model/import/audio-storage descriptions.
javac -d test-out app/src/main/java/com/northman/fieldcom/{Modem,MessageCrypto,SerialPcm,VoicePcm,VoiceModel,RadioVoicePcm,RxMeter,VoiceStream}.java tests/*.java
java -cp test-out ModemTest
java -cp test-out CryptoTest
java -cp test-out com.northman.fieldcom.SerialPcmTest
java -cp test-out DeliveryTest
java -cp test-out com.northman.fieldcom.VoiceTest
java -cp test-out com.northman.fieldcom.RadioVoiceTest
java -cp test-out com.northman.fieldcom.VoiceStreamTest
V0.7.1 radio voice enhancement
Install over V0.7 using the same application ID and signing key to preserve settings, log and imported English model. Do not uninstall first unless necessary. Both voice profiles use the existing Vosk model; no new downloads or dependencies.
1.
Select your working HEADSET or USB audio route and enable voice transcription.
2.
Set Voice audio profile to Automatic (default: radio on wired/USB, original normal on PHONE), or explicitly select Radio voice enhancement. Normal retains the original V0.7 speech preprocessing for A/B comparison.
3.
Start with voice sensitivity 80%, radio noise reduction 45% and digital tone suppression OFF when testing speech. Enable tone suppression if digital tones create false transcripts. A more conservative tone test is used in radio mode; it is a heuristic and will not recognize every modem waveform.
4.
Receive a normal spoken transmission while watching RX AUDIO. The bar is raw peak amplitude (0–100% of full scale), and the text reports RMS and peak dBFS every ~250 ms. Aim initially for speech peaks near -18 to -6 dBFS. HIGH means peak within 1 dB of full scale; CLIPPING means near-full-scale samples were observed (warning held for 1.5 seconds). Lower radio volume if necessary. Analog clipping upstream can occur even at lower measured levels. Use an appropriate attenuated two-way audio interface; never feed a speaker-level signal directly into an unprotected microphone input.
5.
Repeat the same phrase using Normal and Radio profiles to compare. Lower noise reduction toward 0% if quiet syllables disappear; raise it moderately if quiet background causes false recognition. If signal quality is poor, try changing radio volume and audio interface first. No processing restores clipped words.
6.
Verify digital messages and receipts still work. Voice processing runs only on its own copied PCM stream; the modem, TX waveform, encryption and receipt protocol are unchanged. No new serial commands or serial voice support.
Radio processing: 140 Hz high-pass, cascaded 3.6 kHz low-pass sections before 48-to-16 kHz decimation, bounded automatic gain, adaptive soft quiet-noise attenuation with speech hold (~240 ms) and smooth gain ramps. The noise slider controls quiet-noise attenuation, not spectral denoising. At 0%, the band-pass and gain remain active. Existing Vosk endpointing and 20-second maximum recognition segment remain; the speech hold and quiet attenuation can help pauses without hard-gating ordinary speech. Actual improvement depends on radio signal quality. Meter works during non-serial RX even when voice recognition is off. The experimental serial route does not supply meter or voice samples.
V0.7 offline voice transcription
Voice monitoring is off by default. The Vosk Android library and JNA are resolved from Maven Central during Gradle sync. The English model is separately installed once from a ZIP using the Android system file picker, then used offline. The model is not bundled. Download the official model from:
https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip
1.
Build and install V0.7 the same way as V0.6. Internet access is needed for the initial Gradle dependency download and to obtain the approximately 40 MB model ZIP. Keep the ZIP intact on the phone/tablet (Downloads).
2.
Open Settings, scroll to VOICE TRANSCRIPTION / OFFLINE ENGLISH, tap IMPORT ENGLISH MODEL ZIP and select the downloaded file. Import closes Settings without saving any pending changes. Wait for the installed confirmation, then reopen Settings. Allow at least 200 MB free for extraction/model storage; native recognition also requires additional RAM.
3.
Enable voice transcription, optionally enable Save transcripts to local message log (off by default), leave Suppress FieldCom digital tones enabled, and start with sensitivity 60%. Select PHONE for the first bench test or a working HEADSET/USB audio route. Save settings. Wait for VOICE: offline ready and RX status. Speak a short sentence near the phone, then pause to allow the recognizer to finalize it. A separate [RX / VOICE] row appears after a recognized utterance; no call sign is inferred. The displayed timestamp is the time the transcript is logged.
4.
Test actual radio voice reception using the working two-way audio interface. Test a digital FieldCom message and a delivery receipt too. Compare recognition on clean and weak signals; increase sensitivity for quiet speech, decrease it for background noise, and try disabling tone suppression if words are clipped. The sensitivity setting controls a simple RMS noise gate, not a calibrated squelch. The tone filter is a heuristic for the app's 1200/1800 Hz tones, not a guarantee against false transcripts or other digital signals.
5.
Voice decoding uses the same 48 kHz capture stream as the modem, with a separate bounded worker queue and 16 kHz conversion. The digital decoder receives unchanged samples. Voice audio is dropped on queue overflow, during local TX, and when the app pauses; unfinished utterances may be lost. Experimental CH340 serial mode is deliberately not connected to voice recognition until its radio-side audio path is verified. The monitor does not transmit anything, trigger delivery receipts, record raw audio or send audio to a cloud service.
6.
Transcripts are machine-generated and may be wrong (especially call signs, numbers, noise and weak signals). Unsaved transcripts remain in the on-screen log only; saved transcripts use the existing local clear-text history, limited to 200 entries. They are not encrypted; use only where listening/transcribing is authorized. CLEAR LOG removes saved history. The speech engine/model are Apache-2.0 licensed; see https://alphacephei.com/vosk/ and https://github.com/alphacep/vosk-api. Native library runtime and 16 KB page-size compatibility on individual Android devices have not been tested.
Run the expanded desktop Java tests from the project root:
javac -d test-out app/src/main/java/com/northman/fieldcom/{Modem,MessageCrypto,SerialPcm,VoicePcm,VoiceModel,RadioVoicePcm,RxMeter}.java tests/*.java
java -cp test-out ModemTest
java -cp test-out CryptoTest
java -cp test-out com.northman.fieldcom.SerialPcmTest
java -cp test-out DeliveryTest
java -cp test-out com.northman.fieldcom.VoiceTest
java -cp test-out com.northman.fieldcom.RadioVoiceTest
The model-import test uses a synthetic ZIP fixture; it does not validate actual model weights or run speech recognition.
V0.5 experimental CH340 serial connection
The supplied Android-port 1.1 release (commit cb79f22fc9405d72dbe6a29d4b3cf9e23977f2c2) documents TruSDX serial audio in TruSdxSerialSession.kt, TruSdxDirectSerial.kt, and JS8EngineService.kt. FieldCom independently implements the wire protocol, using the same usb-serial-for-android 3.7.3 library (https://github.com/mik3y/usb-serial-for-android, MIT license) and sample rates, 7812 Hz RX and 11520 Hz TX. No JS8Call source code is bundled. The new Gradle dependency is resolved from JitPack during build; the installed app still has no internet permission.
UV-5R compatibility is unverified. The source specifically implements TruSDX, not standard UV-5R firmware. The CH340 USB ID only identifies a USB UART. Unlike the source implementation, FieldCom does not issue frequency-setting or mode-setting commands; it requests a US unsigned-PCM stream using UA1; (speaker enabled) and tests its framing and sample rate without requiring a frequency reply. A valid stream is required before SEND is enabled. This is a conservative compatibility check, not proof of safe or successful RF transmission. The frequency remains set on the radio. Select this experimental mode only for an intended compatible serial radio; otherwise choose a previously working audio mode.
1.
Build as before, allowing Gradle to resolve the new dependency. Install over V0.4 if signed with the same debug key. Close JS8Call, then connect a single CH340 1A86:7523 cable and select CH340 serial / TruSDX-compatible (experimental) in Settings. Save, grant USB access, and observe the status. If permission was denied, unplug/reconnect and try again.
2.
First check RX without pressing SEND. If the status says no verified PCM stream, copy the exact status; no TX is enabled. Switch back to a working audio mode if needed. To retry, reconnect the cable or save settings again. The app does not repeatedly probe an incompatible device while it remains connected.
3.
Only if RX is verified, test a short clear-text message to another FieldCom device with both stations authorized to operate. A second FieldCom station may use its existing working audio mode. No JS8Call on-air interoperability is added. Monitor the transmitter and verify PTT releases; if it remains keyed, switch the radio off immediately. A cable disconnection or hardware fault may prevent a software RX command reaching the radio. Delivery is not confirmed by local TX completion.
4.
The standalone tests pass 40 modem cases, 11 crypto checks and five simulated serial sample conversion round trips. No actual Android compilation, USB device, radio PTT or over-the-air test was possible in the build environment. Serial timing and real device behavior are unverified.
Optional encryption (v0.2)
Clear transmission is the default and interoperates with v0.1. For off-air acoustic testing or a radio service where encrypted data and the equipment are authorized, open Settings, generate a random 256-bit key, and privately transfer its 64 hexadecimal characters to the other phone. Enter the same key there. Enable Encrypt outgoing messages and confirm authorized use on each device that will send encrypted text, then save. The receiver can decode encrypted packets when a key is loaded even if its outgoing encryption toggle is off. Wrong or missing keys cause encrypted packets to be ignored. Never distribute the key over the clear radio channel. Use randomly generated keys, not human-chosen hex strings.
US amateur radio prohibits messages encoded to obscure their meaning (47 CFR 97.113(a)(4)); do not enable encryption on ham frequencies. Other services have their own rules. The confirmation checkbox is informational, not a frequency detector or legal authorization. See https://www.law.cornell.edu/cfr/text/47/97.113.
The key and encryption toggle are session-only; they are not saved and reset when the activity is recreated. Secure messages appear in the current log but their bodies are replaced with placeholders in saved history. Clear messages are still saved normally. Call signs, time, packet lengths, and other metadata are not confidential. A shared key authenticates packets as coming from someone with that key, not a uniquely verified operator. No forward secrecy, key exchange, persistent replay defense, or independent security audit. Screen contents and the keyboard/clipboard may expose plaintext or keys; handle them accordingly.
Protocol v2 keeps v1 modulation, sync, length and CRC. The header is version 2, ID, call length, and call. The body after the header is a random 12-byte nonce, AES-256-GCM ciphertext, and 16-byte authentication tag. Header is authenticated as associated data. All fields except the message body remain visible; CRC covers the whole frame. Maximum plaintext remains 160 UTF-8 bytes, with 28 extra bytes (about 1.12 seconds at 200 bits/s). v0.1 receivers cannot decode encrypted packets. No automatic fallback to plaintext occurs if encryption fails.
Build the APK
1.
Install Android Studio from https://developer.android.com/studio and Android SDK Platform 35 (SDK Manager), plus SDK Build Tools 34.0.0. Use JDK 17 and Gradle 8.9 with Android Gradle Plugin 8.7.3.
2.
Extract the ZIP. Open the FieldCom directory (the directory containing settings.gradle) in Android Studio. If the IDE requests a Gradle installation, install Gradle 8.9 from https://gradle.org/releases/ and select it as the local Gradle distribution in Settings > Build, Execution, Deployment > Build Tools > Gradle. No wrapper binary is included. Sync the project. Internet is needed to acquire build dependencies the first time.
3.
Select Build > Build Bundle(s) / APK(s) > Build APK(s) (wording varies by Studio version), or run gradle :app:assembleDebug from the project directory. The APK should appear at app/build/outputs/apk/debug/app-debug.apk if the build succeeds.
4.
Install the debug APK on both phones. Android may ask permission to install apps from the file manager. Open FieldCom and grant microphone access.
Optional: a GitHub Actions workflow is included in .github/workflows/build.yml. If you choose to put the project in your own GitHub repository, Actions can build a debug APK artifact. This workflow has not been executed here.
First test (no radio needed)
•
Open FieldCom on two Android phones. In Settings select Phone speaker + microphone on both; enter distinct local test call signs such as TEST1 and TEST2. These are only for off-air acoustic testing, not actual radio transmissions.
•
Place phones near each other, with moderate media volume. Wait until both show RX. Enter a short message and press Send. The receiving phone should display TEST1: message if it decodes successfully. Try the other direction. Do not transmit on both at once.
•
Change TX gain and phone volume if audio is too quiet or distorted. The built-in acoustic test is intended as a diagnostic, not a verified hardware test.
Connect two Baofeng UV-5R radios (or similar analog FM radios)
Each phone needs a compatible two-way radio audio interface providing radio speaker audio to the phone microphone and phone playback to the radio microphone, with correct signal levels and wiring. Use a radio-specific isolated/attenuated interface for the radio's Kenwood-style two-pin socket. An Android-compatible USB audio device with a mic input and output or a compatible 3.5 mm TRRS headset interface can be used. A regular USB programming cable, ordinary headphone-only cable, or direct speaker-level-to-mic wiring is not suitable. Do not connect unattenuated radio speaker outputs to phone microphone inputs.
•
Choose USB or HEADSET in FieldCom settings. The USB interface must be recognized as an Android audio input and output, not merely a serial device. Headset mode requires a wired headset with a recognized microphone, not an output-only plug. A USB-C adapter must also support input. Actual support varies by handset, dongle, and radio interface. If WAIT remains, check device recognition and microphone permissions.
•
Use your actual authorized call sign on air. Set both radios to the same authorized analog FM simplex channel and compatible bandwidth. Use an appropriate data allocation, observe local band plans/rules and licensing, and verify the channel is clear before transmitting. Repeaters are not assumed or required; their policies, timing and audio filtering can prevent decoding. There is no automatic relay.
•
Start with low TX audio level and sensible radio/phone volume, and increase cautiously. Enable VOX if the audio interface supports it, or use the radio/interface manual PTT. For manual PTT hold it before pressing Send and until the TX indication ends. In USB audio, HEADSET and PHONE modes FieldCom does not itself key the transmitter. VOX lead-in defaults to 1000 ms and can be adjusted up to 3000 ms. The transmit tone begins during lead-in. Some cables or radios do not key via VOX.
•
Wait for RX status on both phones. Type and send; the other station listens and displays the message when the CRC verifies. If a packet is lost, manually resend. No automatic retries or acknowledgements.
•
Keep the app visible. Switching apps stops the audio session and can cancel an in-progress send. The app never needs internet for messaging.
Protocol
FieldCom v1, not JS8: 48 kHz signed mono PCM, continuous-phase 2-FSK, 200 bits/s, 1200 Hz=0 and 1800 Hz=1. Lead-in tone, 64 alternating bits, 32-bit sync 0xDDAA96E7, 16-bit big-endian body length, version byte 1, 32-bit message ID, 8-bit call sign length, ASCII call sign, UTF-8 text, CRC-32 (length+body), then 200 ms tail. MSB first. Maximum 160 UTF-8 message bytes and 16 call sign characters. Eight receiver timing phases with sliding quadrature tone correlation; repeated phase detections deduplicated by call sign and message ID. CRC detects corruption but does not correct it or authenticate the sender. Typical frame time for a 30-byte message and five-character call sign is about 3.3 seconds with default lead-in. Range depends entirely on the radio link; no JS8 weak-signal performance claim.
Run the tested standalone modem
From the project directory on a machine with a JDK:
mkdir modem-test
javac -d modem-test app/src/main/java/com/northman/fieldcom/{Modem,MessageCrypto}.java tests/{ModemTest,CryptoTest}.java
java -cp modem-test ModemTest
java -cp modem-test CryptoTest
Expected: PASS: 40 modem test cases ... (35 phase-offset noisy loopbacks including duplicate suppression, maximum length, corrupt-frame rejection, noise rejection, recovery, and validation). This simulates PCM, not actual FM radio propagation or Android device behavior.
V0.4 USB diagnostics update
Settings > USB DEVICE DIAGNOSTICS lists Android USB-host descriptors (VID/PID, interfaces, endpoints) and Android audio inputs and outputs. Connect the cable, close other radio apps, open diagnostics, and tap REFRESH or COPY REPORT. This is a read-only scan: no USB device is opened and no serial commands are sent. It does not add serial audio transmission or CAT support. The existing V0.3 modes and modem remain unchanged. Use the report to identify the cable and determine what further hardware-specific support is needed. A USB-to-UART bridge alone does not establish that the connected radio can stream audio over its programming port.
V0.5.1 serial probe diagnostics
AndroidX enabled. The CAT probe tries the frequency inquiry with and without a leading frame delimiter and reports the number of bytes received and up to 24 received bytes in hexadecimal. No new frequency-setting, mode-setting, or PTT commands are added. The existing valid CAT and PCM checks remain mandatory before serial transmission. A zero-byte response does not establish serial-audio compatibility. Reconnect to retry. Android build and hardware validation pending.
V0.5.2 direct RX probe
The 1.1 source starts serial streaming without a frequency-query acknowledgement. FieldCom now requests UA1 (speaker remains on), retries once on silence and requires two consecutive plausible framed audio windows before enabling SEND. The raw RX byte count and hex prefix are shown on failure. No frequency or mode commands are added. The earlier CAT prerequisite described in the historical v0.5.1 section is removed. No physical or Android build validation has been performed.
V0.6: delivery receipts
Based on V0.5.2. AndroidX remains enabled. USB probing, serial audio verification, PTT commands and existing Android audio routes are unchanged; only the decoded frame callback is extended to carry receipt metadata.
1.
Install V0.6 on both devices. Use different valid call signs. For a bench test, select PHONE mode, keep both apps foregrounded and use clear text first.
2.
On the sender, Settings > Delivery Confirmation: enable Request delivery receipt and enter the recipient's exact call sign. Default timeout: 45 seconds after the local audio transmission completes. Longer values allow manual PTT.
3.
The recipient sees the addressed message and a SEND RECEIPT button. Wait at least 6.5 seconds for turnaround; hold radio PTT if needed, tap the button, and keep PTT held until TX completes. Alternatively enable Automatic receipts only on a bench test or a radio setup with working VOX or verified automatic PTT.
4.
For authorized encrypted/off-air use, enter the same 64-character AES key on both devices and confirm authorized use on both. Enable encryption on the sender. The receipt mirrors the incoming packet's encryption, even if the recipient's usual outgoing mode is clear. No key or authentication failure means no encrypted receipt. The sender reports AUTHENTICATED RECEIPT when a matching receipt arrives, or NO CONFIRMATION RECEIVED after timeout.
5.
Optionally enable Automatically resend once for automatic PTT/VOX or bench testing. There is no carrier sensing. Avoid automatic TX on busy channels. Automatic receipts and retries default off and reset when leaving foreground. Manual pending receipts expire after 3 minutes; each request token permits at most two successful receipt transmissions per running app (bounded cache). Only one outgoing receipt-requested message may be outstanding at a time. A timeout is not proof of loss: the original message or its receipt may have been missed. Leaving the foreground interrupts the wait; late receipts after timeout or interruption do not change the old status. No background TX.
Compatibility and security
Ordinary messages without a receipt request retain the original v1/v2 wire format. New addressed messages use v3/v4, and receipts use v5/v6. Older versions ignore these new packet types; upgrade both stations before requesting receipts. A request includes a random 128-bit token and destination call sign; the receipt returns that token to the original sender. AES-GCM authenticates the header, including packet type and sender, and protects the payload (including destination and token). Sender checks peer, destination, token and encryption mode. Clear receipts have CRC error detection only, not authentication. Anyone with the shared key can impersonate another group member; a receipt is not proof of personal identity, reading, or durable storage. Encrypted content is still not saved in history. Receipt status is saved locally; pending waits and queues are session-only. Use encryption only where authorized, never for ordinary amateur radio traffic intended to obscure meaning.
