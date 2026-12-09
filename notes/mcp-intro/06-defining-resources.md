Lesson 6: Defining resources

Link: https://academy.claude.com/courses/introduction-to-model-context-protocol/defining-resources

Resources expose read-only data, like GET handlers. Good for fetching information, not performing actions.

- Direct resource: fixed URI, like docs://documents (a list of ids).
- Templated resource: parameters in the URI, like docs://documents/{doc_id}. The SDK passes them as keyword arguments.
- Set mime_type (application/json, text/plain, application/pdf) so clients know what they got. The SDK serializes the return value.
- Test in the inspector's Resources tab: URIs for direct, Templates for templated.
