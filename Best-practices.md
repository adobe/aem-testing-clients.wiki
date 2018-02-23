A list of best practices when extending the framework and writing tests

# Waiting for resources (polling)
As a rule of thumb, you should never use `System.sleep()`. Always use polling for trying the action until it returns the expected result.

# Content paths
Always use a specific name-spaced path. E.g. add `tst-` prefix to all the resources created. You will later be able to easily identify and clean the generated content

# Specialised clients
The clients are an intuitive way to write reusable code that you will need in multiple tests.
