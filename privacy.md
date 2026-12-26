# Privacy Policy

_Last updated: 26/12/2026_

This policy covers **ShortsUploader**, a private tool that makes short videos and uploads them to the YouTube channels of its
operator, **Te Ti Kai**. Contact: **ymdt142@gmail.com**.

## YouTube API Services

ShortsUploader uses YouTube API Services to upload videos and to read back their status. By using it you agree to be bound by
the YouTube Terms of Service: https://www.youtube.com/t/terms

Google's handling of your data is described in the Google Privacy Policy: https://policies.google.com/privacy

## Who uses it

Only the operator uses ShortsUploader, for channels they own or manage. It has no public sign-up and no other users.

## What it stores

- **A sign-in for each connected channel:** the OAuth client id, client secret and refresh token, encrypted in AWS Systems
  Manager Parameter Store (SecureString). Access tokens are kept only in memory, for at most an hour.
- **For each uploaded video:** its YouTube video id, its channel id, its privacy status, and the title, description and
  tags that the tool wrote. These are stored in the operator's own AWS account.
- **Nothing about other people.** The tool does not read, store or share data about viewers, commenters or any other
  YouTube user. It requests only two scopes: `youtube.upload` (to upload) and `youtube.readonly` (to check the
  connected channel's name and an uploaded video's status).

## Sharing

The stored data is not sold, shared or disclosed to anyone. It never leaves the operator's AWS account, except the video
and its metadata, which are sent to YouTube on upload.

## Keeping and deleting

- Logs are kept for 14 days.
- A channel's sign-in is kept until the operator deletes it, or until access is revoked.
- To delete everything, the operator removes the AWS resources (README, "Remove everything").

## Revoking access

Access can be revoked at any time on the Google account's security page: https://myaccount.google.com/permissions
(choose ShortsUploader, then "Remove access"). After that the tool can no longer upload, and its stored refresh token stops
working. The operator then deletes the stored parameter with `aws ssm delete-parameter`.

## Changes

Changes to this policy are posted on this page with a new date.
