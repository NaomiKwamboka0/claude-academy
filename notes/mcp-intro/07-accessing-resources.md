Lesson 7: Accessing resources

Link: https://academy.claude.com/courses/introduction-to-model-context-protocol/accessing-resources

The client needs a read_resource(uri) method: call session.read_resource(AnyUrl(uri)), take contents[0], parse the text as JSON if the MIME type is application/json, otherwise return the text.

Typing @ in the CLI lists resources. The chosen document goes straight into the prompt, so Claude doesn't need a tool call to fetch it.
