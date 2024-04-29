# Generate Background Story Endpoint

## Overview
The Generate Background Story endpoint is designed to generate a background story for the ideation phase of the text-based interactive fiction authoring process. The endpoint accepts a JSON payload containing specifics such as the story's genre, title, initial story outline, character profiles, and the maximum word count for the background story.

## Endpoint
`POST /api/generate-background-story/`

## Headers
Content-Type: application/json

## Request Body

The request body should be structured as follows:

```json
{
  "title": "string",
  "genre": "string",
  "initial_story_outline": "string",
  "character_profiles": [
    {
      "name": "string",
      "traits": "string",
      "background": "string"
    }
  ],
  "max_words_background_story": "integer"
}
```
## Fields
* title (string, required): The creative title of the story.
* genre (string, required): The genre category the story falls under (e.g., fantasy, sci-fi, mystery, romance, horror).
* initial_story_outline (string, required): A concise summary or concept outline for the narrative.
* character_profiles (array, optional): An array of objects, each representing a character profile with the following attributes:
  * name (string): The character's name.
  * traits (string): Descriptive traits of the character, typically adjectives separated by commas.
  * background (string): The backstory or relevant historical details for the character.
* max_words_background_story (integer, optional, default: 300): The approximate maximum word count for the generated background story.
## Example Request
```json
{
  "title": "The Missing Cookie Jar",
  "genre": "Detective / Mystery",
  "initial_story_outline": "In the small town of Willow Creek, a famous cookie jar, a cherished memory gifted by her husband, disappears from Mrs. Baker's kitchen. Distressed, Mrs. Baker calls a local detective to find it. To solve the mystery, the detective starts by interviewing two people who might have information about the missing cookie jar.",
  "character_profiles": [
    {
      "name": "Detective Alex",
      "traits": "Smart, Curious",
      "background": "Detective Alex is good at finding things and solving puzzles. Alex helps people in town when something is lost or missing."
    },
    {
      "name": "Mrs. Baker",
      "traits": "Kind, Worried",
      "background": "Mrs. Baker loves baking and always shares cookies with her neighbors. She is sad because her favorite cookie jar is missing."
    },
    {
      "name": "Jack",
      "traits": "Playful, Helpful",
      "background": "Jack is a young boy who loves cookies. He plays in the park near Mrs. Baker's house and knows everyone in town."
    }
  ],
  "max_words_background_story": 300
}
```

## Response
- Success: Returns a JSON object containing the generated background story.
- Error: Returns an error message and status code indicating the nature of the error.

## Example Response
```json
{
    "generated_background_story": "Title: The Missing Cookie Jar\nBackground Story: In the quaint town of Willow Creek, nestled amidst rolling hills and blooming gardens, lies a mystery that has captivated its residents. The setting is modern day, yet the town exudes a timeless charm, where everyone knows each other and traditions hold strong. Detective Alex, a local hero renowned for solving the most puzzling mysteries, is called upon when Mrs. Baker, a beloved figure known for her delicious cookies and kind heart, reports her precious cookie jar missing. This isn't just any cookie jar; it was a gift from her late husband, making it an irreplaceable memento filled with memories and love. The disappearance shakes the community, stirring a mix of concern and curiosity. Mrs. Baker, distraught yet hopeful, trusts that Detective Alex can unravel the mystery. The detective's first leads point to Jack, a playful yet helpful boy who often played near Mrs. Baker's home and admired the cookie jar. As the investigation unfolds, interactive elements like Mrs. Baker's recipe book, a map of the town, and Jack's toy binoculars become crucial clues, providing players with tools to explore various locations like the local bakery, the park, and hidden nooks within Mrs. Baker's cozy home. Players navigate through engaging dialogues and puzzle-solving tasks that reveal not only the whereabouts of the missing jar but also secrets that the townsfolk have kept hidden. As players interact with objects and locals, subplots involving other missing items and hidden treasures in Willow Creek emerge, expanding the narrative and enriching the game world. The search for the cookie jar becomes a deeper investigation into the bonds that hold the community together, testing the detective’s skills and the player’s ingenuity."
}
```

## Handling Multiple Character Profiles
To include multiple character profiles in the request, add additional objects to the character_profiles array (see Example Request). Each object must contain the name, traits, and background keys. There is no strict limit to the number of character profiles that can be included.

## Usage Notes
* This endpoint is best used for initial narrative ideation phases.
* Ensure character profiles are detailed to generate a rich narrative.
* Ensure that the request body is properly formatted as JSON. Malformed JSON will result in a 400 Bad Request error.