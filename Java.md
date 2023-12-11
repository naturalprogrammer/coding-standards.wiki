# Java Spring

## Integration (MVC) Test Naming

Name the integration tests by the controller. E.g. An MVC integretion test for getting user, whose end-point reside in `GetUserController`, should be named as `GetUserControllerMvcTest`. Because, then, you'll be able to browse to the test using Intellij IDE (Ctrl-Shift-T).