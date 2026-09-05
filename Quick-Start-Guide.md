_Reading time: 4 minutes_

# The Scoreboard

The NSO Bridge scoreboard is designed to look very similar to the scoreboard display that that is used by the popular scoreboard app CRG. NSO Bridge's scoreboard is designed to be easy to learn. To make NSO Bridge as easy to learn as possible, NSO Bridge differs from CRG in a few ways. The NSO Bridge scoreboard displays the required critical game information in a highly visible manner, as is required by [_The Rules of Flat Track Roller Derby, January 1 2025_](https://static.wftda.com/rules/wftda-rules.pdf) by the WFTDA.

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/12a776e4-c6d6-4f46-aad9-6f65f0656d4b">
      <br>
      A screenshot of the entire scoreboard.
    </td>
  </tr>
</table>

The primary differences in the scoreboard display between NSO Bridge and CRG are listed in the sections below.

## Lead Jammer, Lost Lead, and Star Passes

An icon is displayed above a the team's jam score. Depending on the state of the jammer, one of three icons may be shown. If the jammer has been declared lead, a filled-in star is visible. If the jammer has lost lead eligibility, but may or may not have been declared the lead jammer, a star outline with a strikethrough is displayed instead. If the jammer has legally completed a star pass, the letters **SP** are shown.

<table align="center" width="full">
  <tr>
    <td valign="top">
      <img src="https://github.com/user-attachments/assets/65eac5a1-4fbe-477b-a371-d46bf5e313b0" width="full">
      <br>
      The lead jammer is indicated with a filled in star.
    </td>
    <td valign="top">
      <img src="https://github.com/user-attachments/assets/f451d160-b0df-49b8-a9b0-7e5f5b60ed9a" width="full">
      <br>
      This jammer has lost lead eligibility.
    </td>
    <td valign="top">
      <img src="https://github.com/user-attachments/assets/00505368-e5ee-41b5-be4b-2b43871267ca" width="full">
      <br>
      The jammer has legally completed a star pass.
    </td>
  </tr>
</table>

## Initial Passes

During the jammer's initial pass, the team's jam score is displayed as a dash instead of 0. This can be useful to determine whether or not the jammer has completed their initial pass. When the jammer has not yet completed their initial pass, a dash is displayed.

## Jammer Names

NSO Bridge does not currently support lineups so jammer names are not currently displayed under their team score like they are in CRG. Still, to ensure that NSO Bridge feels as similar to CRG as possible the word "Lead" is displayed under the appropriate team when their jammer has been assessed lead jammer status. When the jammer has earned lead jammer status, their name is underlined - it does not flash red as in CRG.

<table align="center" width="full">
  <tr>
    <td valign="top" width="50%">
      <img src="https://github.com/user-attachments/assets/65eac5a1-4fbe-477b-a371-d46bf5e313b0">
      <br>
      The lead jammer is underlined. Also note that since the initial pass has been completed, the jam score is displayed as zero.
      </td>
    <td valign="top" width="50%">
      <img src="https://github.com/user-attachments/assets/00505368-e5ee-41b5-be4b-2b43871267ca">
      <br>
      The initial pass has not been completed so the jam score is a dash.
    </td>
  </tr>
</table>

## Jam Ending Display

When a jam has ended, its jam timer is replaced with the reason that jam was ended, if that reason is known. The following reasons may be displayed:

- **Called** is shown when the lead jammer has deliberately ended the jam.
- **Time** is displayed when the jam timer has completely elapsed.
- **Injury** is displayed when the jam ended early due to an injury on the track. 
- A dash is shown if it is not known why the jam ended.

<table>
  <tr>
    <td>
      <img alt="The Jam Ending Display" src="https://github.com/user-attachments/assets/1e4c1ab3-5d19-4812-81fc-be8cfe0688bf">
      <br>
      This jam has been called by the lead jammer.
    </td>
  </tr>
</table>

# Operating the Scoreboard

An in-depth scoreboard operation guide is coming soon!

# Contributing

Everything in this app was created by a human being. The use of AI in this project is not permitted.

A priority of this project is to include a comprehensive developer guide so that anyone may contribute to its success. If you are interested in contributing and would like to expedite the creation of a developer guide, please create an issue on this repository! 

## Planned Features and To-Dos

Below is a list of features that are currently planned or in-progress.

- Timeout and Official Review editing
- Time to Derby countdown for pregame and halftime
- Lineup editing and Rosters
- Detailed timeout information and editing
- Penalty tracking
- Scorebug for displaying Bout information on livestreams
- Dark mode