# Component Hierarchy

## General

+ `App`
  + `NavBar` 
    + `ServerIndexContainer`
      + `ServerIndex`
        + `ServerIndexItem`
  + `MainPage` (all other components are rendered inside here)

## Session Form

+ `SessionFormContainer`
  + `SessionForm`

## Dashboard

+ `DMessageIndexContainer`
  + `DMessageIndex`
    + `DMessageIndexItem`

+ `FriendIndexContainer`
  + `FriendIndex`
    + `FriendIndexItem`

+ `DashboardNavBar`

## Direct Message Show

+ `DMessageIndexContainer`
  + `DMessageIndex`
    + `DMessageIndexItem`

+ `DMessageShowContainer`
  + `DMessageShow`

+ `MessageFormContainer`
  + `MessageForm`

## Server Show

+ `ChannelIndexContainer`
  + `ChannelIndex`
    + `ChannelIndexItem`

+ `MemberIndexContainer`
  + `MemberIndex`
    + `MemberIndexItem`

+ `ChannelShowContainer`
  + `ChannelShow`

+ `MessageFormContainer`
  + `MessageForm`

## Server Form

+ `ServerFormContainer`
  + `ServerForm`