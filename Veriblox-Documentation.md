| :bangbang: | This documentation wiki is currently being worked on and is not finished. If you don't find any information you need here, please inform our Support Server
| :--------: | :---

Welcome to the VeriBlox Documentation!

# Legends
## Arguments
`<argument:ArgumentType>` - Arguments between less and greater than symbols are required arguments.
`[argument:ArgumentType]` - Arguments between bracket symbols are optional arguments.

## Argument Types
`Text`   - This indicates if the argument is text only.\
`Num`    - This indicates if the argument is numbers only.\
`Choice` - This indicates if the argument is a choice.\
`Role`   - This indicates if the argument is a discord role.\
`Member` - This indicates if the argument is a discord member.

# Getting Started
## Server Verification Setup
To setup a VeriBlox Verification Channel, type in the following below.
```
/setup <verifiedrole:Role>
```

# Moderation
## Kicking
To kick a member in your server with VeriBlox, type in the following below.
```
/kick <member:Member> <ban_rblxaccount:Choice> [reason:Text]
```

## Banning
To ban a member in your server with VeriBlox, type in the following below.
```
/ban <member:Member> <ban_rblxaccount:Choice> [reason:Text]
```

## Banning Roblox Account
To kick or ban a member in your server including their Roblox Account, you can set the `ban_rblxaccount:Choice` to Yes.
```
/kick <member:Member> ban_rblxaccount:Yes [reason:Text]
```
```
/ban <member:Member> ban_rblxaccount:Yes [reason:Text]
```

## Unbanning Roblox Account
To unban a Roblox Account in your server, you can type in the following below.
```
/unban <username:Text>
```

# Tools
## Veriblox MaLBlock
VeriBlox Malicious Link Blocking removes any malicious links in your server sent by users. you can type in the following below.
```
/malblock
```
This can be Enabled or Disabled by using the command again.

