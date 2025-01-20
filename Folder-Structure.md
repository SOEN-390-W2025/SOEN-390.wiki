## Project Folder Structure
### Folder Overview
The project follows a Model-View-ViewModel (MVVM) architecture pattern.
* Model represents the data and business logic.
* View handles the presentation layer and user interaction
* ViewModel acts as a bridge between the other two layers
![mvvm-pattern-diagram](https://media.discordapp.net/attachments/1328540007631290379/1330998047521374350/image.png?ex=67900407&is=678eb287&hm=339ff877aa65af6a3eb6f5abacae3c54ed871722de41cb93ff2c982caab0e9a5&=&format=webp&quality=lossless)

***

### Folder role/layer division
**/lib/core/ (Frontend)**
* /ui - contains widgets, themes and styling **[View]**
* /utils - contains any type of utility classes for date formatting or data validation will be stored here **[ViewModel]**

**/lib/data/ (Backend)**
* /repositories - contains classes that manage data access. **[Model]**
* /services - classes for accessing external services such as Google Maps API **[Model]**
* /domain-models - classes used to store information like points of interest (classrooms, bathrooms, water fountain, vending machines, etc.) **[ViewModel]**

**/lib/routes (Frontend)**
* this folder will contain necessary classes to implement the navigation logic between pages **[View]**

**/assets/ (Frontend)**
* /images - contains images used in our app as backgrounds, icons, etc.
* /maps - contains images used to display the indoor layout of buildings

**Platform Specific Folders (Roles:TBD)**
* the android, ios, linux, macos, web, and windows folders
* these folders contain any classes needed for developing platform specific features
* different platforms require different components to function properly
* the association of roles to these folders will vary depending on our project needs

![task-division-diagram](https://media.discordapp.net/attachments/1328540007631290379/1331015586490355722/task-division-diagram.png?ex=6790145c&is=678ec2dc&hm=e798ed207094e518d230118913b537c0c255c840139a420e8d3587574b7025c6&=&format=webp&quality=lossless)