Welcome to the Jamf-Binary-Repair wiki!

**Overview**

This script automates the process of redeploying the Jamf Management Framework to macOS devices in a Jamf Pro environment. It is designed for enterprise environments where devices may require framework repair due to failed communications or outdated MDM commands.

Key functions include:
Recalculating smart group memberships.
Flushing pending and failed MDM commands.
Redeploying the Jamf Management Framework to target devices.

**Features**

Fully automated redeployment process for Jamf-managed Macs.
Uses Jamf Pro API v1 with Bearer token authentication.
Retrieves target computers from a specified smart group.
Handles pending/failed MDM commands cleanup before redeployment.
Minimal Admin input required (Jamf Pro URL, username, password).
Clean output for tracking progress.

**Prerequisites**

macOS system with zsh shell.
curl, xmllint, and plutil installed (default on macOS).
Jamf Pro login credentials with sufficient permissions:
Access to smart/computer groups.
Permission to flush MDM commands.
Permission to redeploy Jamf Management Framework.

Usage

Place the script on a macOS device.
Open Terminal and navigate to the script location.
Run the script: 
chmod +x /pathtofile/JamfBinaryRepair.sh
Provide the requested inputs:
Jamf Pro URL (e.g., https://company.jamfcloud.com/)
Jamf Pro user account
Password for the user account

The script will:

Recalculate the smart group Last Checkin Binary Repair.
Flush any pending or failed MDM commands for the group.
Redeploy the Jamf framework to all computers in the group.
Monitor the output to see progress for each computer.

Scenarios Where This Script Can Be Used

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:////Users/nisar/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip.htm">
<link rel=File-List
href="file:////Users/nisar/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial;
	mso-generic-font-family:auto;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	border:.5pt solid windowtext;}
.xl66
	{font-family:Arial, sans-serif;
	mso-font-charset:0;
	border:.5pt solid windowtext;}
-->
</style>
</head>

<div dir=ltr>

<body link="#1155CC" vlink="#1155CC">


Type | Symptoms | Cause
-- | -- | --
Jamf binary missing | Computer won’t show a recent check-in or   inventory but will accept MDM commands. | Jamf binary is missing or corrupt.
Jamf Device Signature Errors | Computer won’t show a recent check-in but will   accept MDM commands. | Two-way communication between the computer and   Jamf Pro Server can’t be established.
Apple Push Notification service   (APNs) MDM Commands broken | Pending Management commands are older than the   most recent check-in. | Expired or invalid MDM Profile, expired or   invalid APNs Certificate, or pending commands that are “stuck”.



</body>

</html>
