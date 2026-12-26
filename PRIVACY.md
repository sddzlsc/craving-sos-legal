# Craving SOS — Privacy Policy

**Effective date:** 26 December 2026  
**App:** Craving SOS: Quit Smoking for iPhone  
**Developer:** Shoucong Li / Beijing Wanwei Suda Technology Co., Ltd.  
**Contact:** [Open a support issue](https://github.com/sddzlsc/craving-sos-legal/issues)

## The short version

Craving SOS is local-first. It has **no account, no server backend, no analytics SDK, no advertising SDK, and no cross-app tracking**. The developer does not receive your quit plan, craving logs, notes, garden, or derived insights. Those are stored on your device and are used only to show your own progress, run the local pattern engine, and update the app's widgets, Live Activities, and notifications.

The only network activity is Apple's StoreKit service for the optional one-time Pro purchase and Apple's standard App Store services. If you choose the optional Apple Foundation Models coach, the app requests the on-device system model only and does not call a developer-operated server or third-party AI API.

## What you enter into the app

You may enter or generate:

- onboarding choices such as whether you are quitting now or cutting down, your quit or start date, cigarettes per day, pack price, pack size, currency, and motivations;
- craving-session details such as start time, intensity before and after, selected triggers, selected alternative task, duration, whether the urge was met or you smoked, and optional notes;
- derived statistics and insights (for example, clean time, estimated cigarettes avoided, estimated money kept, trigger counts, time-of-day clusters, garden state, and earned points);
- preferences such as appearance, theme, language, and whether local pattern reminders are enabled.

This information is stored in the app's protected local container. The main local data file is excluded from device backups where the operating system supports that setting. A small summary is mirrored in the shared app container used only by the app and its own WidgetKit extension so that widgets and Live Activities can show current progress; that small summary follows your device's iOS backup settings.

We do not collect precise or coarse location, contacts, photos, health records, advertising identifiers, or a list of the other apps on your device. No account or email address is required.

## Notifications and Live Activities

Pattern reminders are optional. If you enable them, the app asks iOS for notification permission and schedules local notifications on your device from your own logs. No push-notification server is involved. You can change this in the app or in iOS Settings.

Live Activities and widgets are rendered by iOS from data already on your device. They are not uploaded to us.

## Purchases

Pro is an optional, one-time, non-consumable in-app purchase processed by Apple. Apple may provide the app with product information, a signed transaction, purchase status, and entitlement status through StoreKit. We do not receive your full payment-card details, billing address, or Apple Account password. Apple's handling of purchase data is governed by Apple's privacy policy. The app stores only what is needed locally to unlock Pro and to support **Restore Purchases**.

## On-device intelligence

The core analysis is a deterministic, local rule engine. On supported devices and system versions, you may choose to use Apple's Foundation Models framework for a short, personalized coaching note generated from a compact summary of your own logs. The app requests the on-device system model, checks availability at runtime, and falls back to the local rule-based text when the model is unavailable, disabled, still preparing, or unsupported for the current language. We do not operate a cloud-model fallback, maintain API keys, or send your logs to a third-party model provider.

## Device backups and uninstalling

We do not provide cloud sync. iOS settings may include or exclude app data in your device backup. If you delete the app, the app's local data is deleted with it. Apple may still retain purchase records so that **Restore Purchases** can work after reinstalling. You can delete all local app data at any time from the app's Settings.

## Data sharing

We do not sell, rent, or share your app data with advertisers, data brokers, or other third parties. Apple processes App Store distribution, StoreKit purchases, and optional system services under its own terms and privacy policy. We may publish aggregate, non-identifying download or sales totals if Apple provides them to us, but those reports do not identify you.

## Your choices and rights

- **Delete local data:** in the app, open Settings → Data → Delete all data. This removes your logs, profile, garden, saved insights, and widget summary from the app's containers.
- **Disable reminders:** turn off Pattern reminders in the app or notifications for Craving SOS in iOS Settings.
- **Restore or manage Pro:** use Restore Purchases in the app; manage purchases and refunds through Apple.
- **Contact us:** open an issue in this repository. Do not include private craving notes or other sensitive health details in a public issue. We may ask you to use a private channel if one becomes available.

Depending on where you live, you may have rights to access, correct, delete, or restrict processing of personal data. Because we do not hold an account or server copy of your app data, the in-app controls are the direct way to access or delete it. You can contact us about any remaining question.

## Security and retention

Local data is protected by iOS app sandboxing and your device's own passcode and encryption settings. No method of storage is perfectly secure; protect your device and use a passcode. We retain no server-side copy of your logs. Support issues you post publicly are retained by GitHub under GitHub's policies until removed; you control the content you post.

## Changes

We may update this policy if the app's data practices change. A material change will be reflected by a new effective date in this public document and, where appropriate, an in-app notice before the change takes effect.

## Contact

Questions or requests: [open an issue](https://github.com/sddzlsc/craving-sos-legal/issues). Please do not post personal health information in a public issue.
