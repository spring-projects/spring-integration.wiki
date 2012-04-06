###spring-integration-remote Session Interface

The interface is used by FTP and SFTP modules; in 2.2 a new method was added

    String[] listNames(String path);

This method was introduced in 2.1.1 on a temporary sub-interface

    ExtendedSession<F>

to avoid breaking any user implementations.

This interface has now been removed and the method moved to

    Session<F>

Any user Session implementations must implement this method, to return a simple array of Strings, containing the file names matched to the path. This method is used by the mget command.