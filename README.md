<img src="assets/banner.jpg" alt="Software Developer: a hand-tracked VR game, a snooker game and a DJ app" width="100%">

# Muhammad Dawood

Final-year BSc Computer Science student at the University of London (graduating 2028), based in Greater Manchester and looking for 2027 software engineering internships.

**Portfolio, with the VR gameplay video and playable demos: [dawood2k1.github.io](https://dawood2k1.github.io/)**

The problems I enjoy most are the ones where you can see or hear when the code is wrong: a collision that looks off, audio that clicks, a gesture that fires twice.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)
![JUCE](https://img.shields.io/badge/JUCE-8DC63F?style=flat-square&logo=juce&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Now building: a hand-tracked VR game

<a href="https://dawood2k1.github.io/#vr"><img src="assets/vr-game.gif" alt="Both hands throwing fireballs at a drone in the VR game" width="600"></a>

A Meta Quest game played with bare hands, no controllers: pinch to charge and throw fire, thrust an open palm to Force Push, hold a palm up to phase-step. Most of the work is in the gesture recognition, reading palm direction and hand speed so a power fires when you mean it and stays quiet when you don't. Unity, C#, OpenXR and XR Hands.

The code is private while the game is in development. **[Watch the Chapter One gameplay video](https://dawood2k1.github.io/#vr)** (also on [LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7523352457809235969/)).

## Casebound: highest mark in the session

<a href="https://dawood2k1.github.io/casebound/"><img src="assets/casebound.jpg" alt="Casebound on a phone: the home screen, the theatre scene and an evidence close-up" width="600"></a>

A one-handed courtroom mystery for phones: search the scene, test the evidence, then take the witness's story apart. Two complete cases, offline play, cloud saves secured with PostgreSQL row-level security, and 85 rendered Jest tests. React Native, Expo and Supabase.

It was my final project for Mobile Development at the University of London, where I scored the highest mark of all candidates in the April–September 2026 session (87%).

**[Play it in your browser](https://dawood2k1.github.io/casebound/)** · **[Code](https://github.com/Dawood2k1/casebound)**

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://dawood2k1.github.io/snooker-game/"><img src="assets/snooker.jpg" alt="The snooker table mid-game"></a>
      <br><b>Snooker</b> · <a href="https://dawood2k1.github.io/snooker-game/">play it</a> · <a href="https://github.com/Dawood2k1/snooker-game">code</a>
      <br>Browser snooker with spin, full rules, an aiming guide and a computer opponent at three skill levels.
      <br><sub>JavaScript · p5.js · Matter.js</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://dawood2k1.github.io/webcam-image-processing/"><img src="assets/webcam.jpg" alt="Webcam feed in greyscale and split into red, green and blue channels"></a>
      <br><b>Webcam image processing</b> · <a href="https://dawood2k1.github.io/webcam-image-processing/">try it</a> · <a href="https://youtu.be/ZBYLMcER8F8">video</a> · <a href="https://github.com/Dawood2k1/webcam-image-processing">code</a>
      <br>Live webcam filters written pixel by pixel: colour channels, thresholding, YCbCr and HSV segmentation, and face detection driving blur and pixelation.
      <br><sub>JavaScript · p5.js</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://youtu.be/Yy76vANARSc"><img src="assets/dj-app.jpg" alt="The DJ app's two decks with waveforms, cue pads, EQ and filters"></a>
      <br><b>DJ mixing app</b> · <a href="https://youtu.be/Yy76vANARSc">video</a>
      <br>Two decks with a crossfader, cue pads, jog wheels, three-band EQ, filters, waveforms and a searchable music library.
      <br><sub>C++ · JUCE</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/Dawood2k1/bike-sharing-analysis"><img src="assets/bike.jpg" alt="Correlation matrix of weather and bike rentals"></a>
      <br><b>Bike sharing analysis</b> · <a href="https://github.com/Dawood2k1/bike-sharing-analysis">notebook</a>
      <br>Exploratory analysis and regression of how weather and season change hourly bike-share demand.
      <br><sub>Python · pandas · scikit-learn</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/audio-codec.jpg" alt="Bar chart of file size: original WAV 1,002 KB, fixed Rice coding 857 KB, per-block Rice coding 425 KB">
      <br><b>Lossless audio codec</b> · code on request
      <br>Rice coding for WAV audio with a setting chosen per block: 57.6% smaller on one recording, 4.2% on a noisier one, byte-identical after decoding.
      <br><sub>Python · NumPy</sub>
    </td>
    <td width="50%" valign="top">
      <img src="assets/car-counter.jpg" alt="Diagram of tracked cars crossing a counting line on the road to downtown">
      <br><b>Traffic car counter</b> · code on request
      <br>Detects, tracks and counts moving cars: 13 of 13 downtown-bound cars in two recordings, with no false counts in a manual review.
      <br><sub>Python · OpenCV · SciPy</sub>
    </td>
  </tr>
</table>

### More

- **[Weather Wiz](https://github.com/Dawood2k1/weather-wiz-cpp)** (C++): command-line candlestick charts of 40 years of European temperatures, with filtering and moving-average forecasts.
- **Audio steganography** (Python, NumPy): recovers a message hidden in ultrasound and hides text in WAV audio. Code on request.

## Certificates

- [IBM AI Engineering](https://www.coursera.org/account/accomplishments/professional-cert/S9ZS1KH0N0GL) (Coursera, 2026)
- [IBM Data Science](https://www.coursera.org/account/accomplishments/professional-cert/7VQZJSPSEEFQ) (Coursera, 2024)

## Contact

[![Portfolio](https://img.shields.io/badge/Portfolio-dawood2k1.github.io-FF7A33?style=flat-square&logo=githubpages&logoColor=white)](https://dawood2k1.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-muhammaddawood--dev-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muhammaddawood-dev)
