# Generate ProtoStory Endpoint

## Overview

The Generate ProtoStory endpoint creates a protostory based on the provided inputs. It uses a background story and narrative engineer inputs to generate potential narratives.

## Endpoint
`POST /api/generate-protostory/`

## Headers
Content-Type: application/json

## Request Body
Submit the required and optional parameters to generate the protostory. You can also optionally include a protostory_template to customize the output.
```json
{
  "background_story": "string",
  "protostory_template": "JSON",
  "narrative_engineer_input": "string",
  "number_of_events": "integer",
  "number_of_endings": "integer",
  "number_of_characters": "integer",
  "number_of_locations": "integer",
  "number_of_interactive_objects": "integer"
}

```

## Fields
* background_story (string, required): The foundational story content to be expanded upon.
* protostory_template (JSON, optional): A structured JSON object that defines the output structure to guide the narrative generation process. This configuration dictates how the generated narrative is organized, including the sequence of events, character development, and plot progression, ensuring that the narrative aligns with specific storytelling frameworks or requirements.
* narrative_engineer_input (string, optional): Additional narrative elements or direction provided by the author.
* number_of_events (integer, optional): The desired count of distinct plot lines to be developed within the narrative.
* number_of_endings (integer, optional): The number of different endings to be crafted for the interactive narrative.
* number_of_characters (integer, optional): The total number of characters to be included in the narrative.
* number_of_locations (integer, optional): The count of unique settings or locations where the narrative will unfold.
* number_of_interactive_objects (integer, optional): The number of objects within the narrative that the reader can interact with.

## Example Request
```json
{
}
```

## Example Response
```json

{
}
```

## Usage Guidelines
* Detailed background stories and author inputs allow for more more complex and engaging narratives.
* Providing narrative_structure and ontology_description can significantly influence the direction and depth of the generated narrative.
* The specified numbers for events, endings, characters, locations, and interactive objects help define the narrative's breadth and complexity, allowing for customization of the narrative experience.






