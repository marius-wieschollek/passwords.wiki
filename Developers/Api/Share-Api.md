The share api provides functionality to share passwords with other users on the same server.
This api is restricted by the sharing settings of the server, so
the [related server.sharing.* settings](./Settings-Api#scopes-and-settings) should be checked before using it.

# The Share Object

| Property      | Type       | Writable | Description                                                    |
|---------------|------------|----------|----------------------------------------------------------------|
| id            | string     | no       | The UUID of the share                                          |
| created       | int        | no       | Unix timestamp when the share was created                      |
| updated       | int        | no       | Unix timestamp when the share was updated                      |
| expires       | int / null | yes      | Unix timestamp when the share will expire                      |
| editable      | bool       | yes      | Whether or not the receiving user can edit the password        |
| shareable     | bool       | yes      | Whether or not the receiving user can share the password again |
| updatePending | bool       | no       | Whether or not data changes for this share are in queue        |
| password      | string     | yes      | The UUID of the password                                       |
| owner         | object     | yes      | Object with the id and the full name of the owner              |
| receiver      | object     | yes      | Object with the id and the full name of the receiver           |

#### Detail Levels

| Level     | Description                                                     |
|-----------|-----------------------------------------------------------------|
| model     | Returns the base model                                          |
| +password | Fills the password property with the base model of the password |

#### Enhanced API special properties

The property "password" is also processed if necessary.

| Property      | Type   | Description                                               |
|---------------|--------|-----------------------------------------------------------|
| type          | string | Object type, the value is "share"                         |
| created       | Date   | Date when the share was created                           |
| updated       | Date   | Date when the share was last updated                      |
| expires       | Date   | Date when the share will expire                           |
| owner.icon    | string | Url of the default avatar icon of the owner in 32x32px    |
| receiver.icon | string | Url of the default avatar icon of the receiver in 32x32px |

#### Notes

- Shares have no revisions
- The value of the `password` attribute is different for the owner and the receiver
- The `shareable` will always be `false` for the receiver if resharing is disabled system wide

# Available api actions

| Action                                                  | Url                                       | Method   | Description                                 |
|---------------------------------------------------------|-------------------------------------------|----------|---------------------------------------------|
| [list](./Share-API/Share-List-Action)                   | `/api/1.0/share/list`                     | POST+GET | List all shares with the given detail level |
| [show](./Share-API/Share-Show-Action)                   | `/api/1.0/share/show`                     | POST     | Show a share                                |
| [find](./Share-API/Share-Find-Action)                   | `/api/1.0/share/find`                     | POST     | Find shares matching given criteria         |
| [create](./Share-API/Share-Create-Action)               | `/api/1.0/share/create`                   | POST     | Create a new share                          |
| [update](./Share-API/Share-Update-Action)               | `/api/1.0/share/update`                   | PATCH    | Update an existing share                    |
| [delete](./Share-API/Share-Delete-Action)               | `/api/1.0/share/delete`                   | DELETE   | Delete a share                              |
| [recipients](./Share-API/Share-Recipients-Action)       | `/api/1.0/share/recipients`               | POST+GET | Find users and groups to share with         |
| [resolve group](./Share-API/Share-Resolve-Group-Action) | `/api/1.0/share/recipients/resolve-group` | POST     | Temporary endpoint to resolve group members |
| ~~[partners](./Share-API/Share-Partners-Action)~~       | `/api/1.0/share/partners`                 | POST+GET | Deprecated                                  |








