![image](https://user-images.githubusercontent.com/28987352/179444313-00b83e60-4e83-486e-9cb0-dcdcb2a1525a.png)


This is the most complex part of the application as it involves a lot of different parts within the organization.

First and foremost, this leverages Docker. User-code gets shoved into a container (networking disabled) where their code undergoes a series of tests.

Each language that we want to support will end up being its own repository under the organization. Currently, at time of writing, we support `Python`. So we have 1 Python repo set to private where we have a series of tests.

A [challenge](https://github.com/Programming-Simplified-Community/CommunityBot/blob/main/Data/Challenges/ProgrammingChallenge.cs#L8-L37) represents what we
want from our users. Explains the specifications that they must meet.

The tests in our test repo **must** match these specs! Gotta be fair to our users. In the database, we can [link](https://github.com/Programming-Simplified-Community/CommunityBot/blob/main/Data/Challenges/ProgrammingChallenge.cs#L39-L71) these tests to a challenge!

We can optionally, though untested for now, specify a timeout period. If the user's code for some reason hangs, we don't want it going forever!

Additionally, we need to specify the `language` that this test is associated with. This is what our `/challenges generate` command uses to determine which buttons to add! 

The Docker image is the image generated in our [programming challenges](https://github.com/Programming-Simplified-Community/programming-challenges/pkgs/container/programming-challenges-python) repo under the releases. When the user code is executed we pull this image and shove their code in there.

Since all of our tests are stored in these images we need the ability to specify **which** test package to run. Hence the `DockerEntryPoint` we can specify!

Lastly, we can specify the mount location, where user code needs to be in our container in order for the tests to pickup their code.