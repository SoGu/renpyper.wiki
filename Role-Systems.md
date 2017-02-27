# Role Systems
This page describes the API of the RenpyperRoleSystem object in detail.

Two characters with a completely identical personality may behave very different if they belong to a different part of a Role System. For example, a teacher will always behave differently than a student, and a Lord will behave differently than a peasant. To encode this fact, renpyper uses Role Systems to categorize characters into different Roles within a given system.

## Creating a Role System object
For creating a whole Role System, first create the object itself by using the constructor:

    $ class4a = RenpyperRoleSystem(name = 'Class 4a')

Parameters:
- `name` (optional): Is the name of the Role System.

## Adding Roles to a Role System
To add a Role to the Role System, call `addRole()`:

    $ class4a.addRole(name = 'Teacher', grantablyBy = 'Director', number = 1)

Parameters:
- `name` (required): string. Is the name of the Role.
- `grantableBy` (optional): string. Is the name of the Role that is allowed to grant this Role to a character. E.g. in the above example, only a character that currently has the Role `Director` is allowed to grant the Role `Teacher` to a character.
- `number` (optional, default = 1): integer. Is the number of characters that are allowed to have this Role at the same time. E.g. there may be many students allowed in a Role System, but only one teacher.

## Granting a Role and removing characters from Roles
To grant a character a Role, use `grant()`:

    $ class4a.grant(char = global_characters['Monty'], role = 'Student')

Parameters:
- `char` (required): RenpyperCharacter object. Is the character that should have the role from now on.
- `role` (required): string. Is the name of the Role that the given character should have.

If you want to remove a character from a Role, call `fire()`:

    $ class4a.fire(role = 'Teacher')

Parameters:
- `role` (required): string. Specifies the Role from which the character should be removed.
- `char` (optional): RenpyperCharacter object. Specifies the character that should be removed from this Role. If None, this function does nothing.

## Finding Characters and Roles
If you want to find characters within the Role System, you have a few options.

### `getRole()`
This function returns **one** Role that the given character has. If the character has more than one Role within this Role System, then it is undefined which Role is returned.

    $ larasRole = class4a.getRole(laraCroft.getName())

Parameters:
- `name` (required): string. Specifies the character by its name.

### `getAllRoles()`
This function returns a Python list of **all** Roles that the given character has within the Role System.

    $ listOfLarasRoles = class4a.getAllRoles(laraCrof.getName())

Parameters:
- `name` (required): string. Specifies the character by its name.

### `find()`
This function finds one character that has the specified Role. If there is more than one character with this Role, it is not defined which of these characters will be returned.

    $ currentLord = court.find('Lord')

Parameters:
- `role` (requred): string: Specifies the Role.

### `findAll()`
This function returns all the characters that have the specified Role and returns them as a Python list.

    $ currentStudents = class4a.findAll('Student')

Parameters:
- `role` (required): string. Specifies the Role.

## Asking if a Role is free
If you want to know if there is still room in a Role (e.g. if there are less characters with this role than speficied when creating the role), you can use `isRoleFree()`. This function returns `True` if you can still assign a character to this Role and `False` if you can't.

    $ teacherPositionFree = class4a.isRoleFree('Teacher')

Parameters:
- `role` (required): string. Specifies the Role.