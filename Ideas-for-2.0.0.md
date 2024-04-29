# Rationale

I've decided to make multiple options to instantiate OAS stub 1.x.x servers.
This is based on the idea that not everybody is using Spring DI and it'd be
easier to use DI when I make the application. However it turned out that, at
least for me, as long as there's a built-in server attached, I don't much
care about the underlying servers, moreover, it'd be harmful that if we provide
multiple servers. (i.e. for 1.3.0, we support 3 servers, and 2 DI libraries)
For example, the code base is getting messy like we need to have a lot of
common modules and specific modules. Also, touching native socket is almost
impossible, which means network failure case can't be supported.

Learning these issues, I decided to rebuild the application in a simplified
manner.

# (Draft) requirements

Now, I want to list the requirements here. The application must be:

- Robust and high performance
- Supporting Java 17

These 2 requirements imply that we need to use a reactive way instead of relying
on the virtual thread of Java 21.

- Provides one built-in server, with the capability of both HTTP and HTTPS
- Easy to enhance
- Administration endpoints
- Easy deployable
- Testing components

The last 2 requirements imply that we need at least 2 main modules to provide,

1. Standalone / semi-standalone server
2. Test service (e.g. current `OasStubTestService`) with integrated to
   other testing libraries (e.g. Spring test, or JUnit)

# (Draft) stack

- Reactor netty as the underlying server
- Reactive stream
