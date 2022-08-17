The Af2File class lets applications write to the server’s file system. This is useful for storing information without using a database server, creating log files for debugging, or tracking usage. Also, a directory listing is useful for building a content list of streams or shared objects without using an application server. The Af2File object allows access to the server file system. To protect against any misuse, Affluxis Communication Library allows access to files within a sandbox specified for the virtual host where the application instance is running. A sandbox is a security feature that determines how an application can interact with the local file system, the network, or both the local file system and network at the same time. Restricting how a file can interact with the local file system, or the network helps keep your computer and files safe. The following rules are enforced by the server:
* Af2File objects cannot be created using file path specifications.
* By default, a script can access files and directories only within the vhost directory.
* A slash (/) is used as the path separator.
* The Af2File object path follows the URI convention. Access is denied if a path contains a backslash (\) or if a dot (.) or two dots (..) is the only
string component found between path separators.
* Root objects cannot be renamed or deleted. For example, if a path using the slash (/) is used to create a Af2File object, the vhost folder is mapped.
* The Af2File object invokes the Af2Application.onStatus event handler to report errors when the Af2File class methods fail.
