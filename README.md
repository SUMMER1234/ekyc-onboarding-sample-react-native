# React Native TypeScript project: eKYC Customer Onboarding with the FaceOnLive SDK

## About this use case

Digital onboarding has to prove that the person on camera is the person on the document. The live selfie is the capture and the document photo is the reference, so the match step can be added once your backend is in place.

Verify new customers during digital onboarding by matching a live selfie against the ID document photo.

eKYC Customer Onboarding is a common need for teams building with React Native (TypeScript). This project gives you a working base that uses the FaceOnLive SDK.

## Quick start

1. Download the SDK files from [Face-Recognition-SDK-ReactNative releases](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-ReactNative](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative).
4. Open the project in VS Code and run it on a test device.

Tip: Test on a real device or a development build, since camera access is unreliable in some simulators.

## Highlights

- Remote account opening with a live selfie check
- Matching the selfie against the ID card or passport photo
- Blocking printed photos, screen replays and masks
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-ReactNative), written in TypeScript
- Includes starter TypeScript source files for the app

## Requirements

- Node.js LTS
- React Native CLI or Expo tooling
- An Android or iOS test device
- The FaceOnLive React Native module

## Related FaceOnLive SDKs

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## Project layout

```
ekyc-onboarding-sample-react-native/
├── README.md
├── .gitignore
├── App.tsx
├── src/verifyApi.ts
└── package.json
```

## Security notes

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Notes

Keep your license key out of commits. If you improve the glue code, a pull request is welcome.
