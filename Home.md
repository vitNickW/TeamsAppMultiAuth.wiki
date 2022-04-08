## Problem
When using multiple user accounts to login into a custom Teams application, Teams will end up displaying a blank white screen.

## Goal
In the end, the goal is to be able to [Authorize] access to the application but allowing the user to switch logins in Teams and return the appropriate settings for that login.

## Hypothesis
We believe that the problem stems from the [Authorize] attribute using the default login process that was setup by the .NET Framework’s authentication template and is not properly retrieving the authentication for the Teams logged in user. Removing the [Authorize] defaults to what we believe is the Windows logged in user.

## Background
It is our understanding that a custom Teams App requires client-side authentication. We are currently setup to use Microsoft’s Silent Authentication (but we have a similar problem with SSO) to accomplish this. When using more than one login (e.g., a regular login, admin login, test account [different Tenant], etc.) to authenticate in the app, the authentication appears to occasionally fail resulting in a blank white screen. Placing Teams in debug mode shows the following cors-related error: “Refused to display 'https://login.microsoftonline.com/' in a frame because it set 'X-Frame-Options' to 'deny'. In the past (as early as 2 months ago), we could work around this issue by disconnecting the current Work and School settings in Windows, but that no longer works.

## Steps for Duplicating
1. Setup the application
1. Close Teams
1. Clear your Teams cache
1. Disconnect your Work and School connections in Windows
1. Login into Teams
1. When you encounter _Stay signed in to all your apps_ 
> 1. either **turn on or off** the **Allow my organization to manage my device** 
> 1. click **OK**. DO NOT CLICK "No, sign in to this app only"
