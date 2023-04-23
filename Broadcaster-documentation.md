# Accessing the Broadcast Console

Go to the [console](http://bc.talpa-world.com:5173) in your favorite browser.

Input your broadcaster password to login. You will be redirected to the main screen, the mosaic.

# Layout

## Previews

On the top left corner, those 4 previews are the 4 scenes available to stream to the output.

<p align="center">
<img width="400" alt="Screenshot 2023-04-23 at 14 50 32" src="https://user-images.githubusercontent.com/23266335/233840821-d7c2d444-48c4-4423-9117-2536375d0e8a.png">
</p>

On the right, this is the program preview. It's what end users will see on the streaming platform (Twitch, Youtube...).

<p align="center">
<img width="400" alt="Screenshot 2023-04-23 at 14 51 34" src="https://user-images.githubusercontent.com/23266335/233840859-2a5abfdf-0390-4431-a5bc-4d647e757258.png">
</p>

The black space between the previews and the bottom panel is split in two parts: on the left the upcoming scheduled content, on the right the logs send by OBS.

<img width="100%" alt="Screenshot 2023-04-23 at 14 53 39" src="https://user-images.githubusercontent.com/23266335/233841036-91e29403-458a-4387-b28b-8ba888c0c28d.png">

On the bottom, it's the control panel.

## The control panel

<img width="100%" alt="Screenshot 2023-04-23 at 15 00 47" src="https://user-images.githubusercontent.com/23266335/233841301-73c4a98a-4203-4fbf-a061-d86de433ac38.png">

The 4 gray/yellow buttons on the left, labelled `fallback`, `scheduled`, `slot1` and `slot2` are to switch between scenes. ⚠️ Clicking on one of those will immediately change the scene for the output (aka. program) view.

The LIVE button in the bottom right corner is to trigger on or off the livestream. It's red when the stream in live. ⚠️ Clicking on it will instantly change the livestream state, without confirmation.

The 4 buttons above the LIVE button are to manage the content. The first one, `media manager`, is to upload new MP4 files to the system.

In media manager, pick a file and choose a name for it, then click upload. The upload button will be blinking until the upload is complete. Do not refresh your page or exit it while it's running.

In the fallback settings tab, you can choose one of the files you already uploaded and named as a fallback. Be careful because if fallback is the current selected scene, this will instantly change the video with a somewhat abrupt transition. If you like to have smooth transition, use the scheduler tab instead.

The scheduler tab has 2 inputs: one is for choosing the date and time you want to schedule your content, and the second is to select the already named and uploaded video. Once you're ready, click `schedule`. If you scheduled a content for a future date and time (I hope you did), it will appear in the middle of the screen as scheduled.

In the last tab, the stream settings tab, you can manage things like changing the streaming key, or show/hide the watermark (SelfDev logo in the top right corner).