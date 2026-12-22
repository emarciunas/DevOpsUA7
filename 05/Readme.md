# Homework Assignment

1. Create a container with a bind mount to a directory in your WSL home
   (not under /mnt/c) and store data from the container there. Explain the
   purpose of bind mounts and when they are useful.

2. Set up two containers on a custom (user-defined) Docker network: one runs
   a web server, the other fetches a page from it by container name with curl
   or wget. Document the steps and commands.

3. Run a simple web application with a published port. Test it from WSL and
   from Windows, and check the mapping with docker port. Explain why
   published ports need care (they bypass the host firewall).

4. Create a container that prints a custom message from an environment
   variable (for example docker run -e MESSAGE=Hi alpine sh -c 'echo
   $MESSAGE'). Show that the message changes when you pass a different
   value, and explain the benefits of environment variables.

