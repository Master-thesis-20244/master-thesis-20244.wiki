# Refine Background Story Endpoint

## Overview
The Refine Background Story endpoint is designed to refine and update a background story by incorporating the narrative engineer's feedback. It focuses on making changes primarily to the parts highlighted in the narrative engineer's feedback, ensuring that the revised story aligns closely with the narrative engineer's vision and requirements. 

## Endpoint
`POST /api/refine-background-story/`

## Headers
Content-Type: application/json

## Request Body

The request body should be structured as follows:

```json
{
  "background_story": "string",
  "narrative_engineer_feedback": "string"
}
```
## Fields
* background_story (string, required): The initial background story that needs refinement.
* narrative_engineer_feedback (string, required): Specific feedback from the narrative engineer suggesting desired changes or improvements to the story.

## Example Request

```json
{
  "background_story": "Title: The Missing Cookie Jar Background Story: In the quaint, fantasy town of Willow Creek, nestled within the whispering forests where magic lingers like morning mist, there lies a story that melds the everyday with the enchanted. It’s a tale not of grandioresque battles or towering castles, but of a cherished cookie jar, vanished from the warm kitchen of Mrs. Baker, a kind-hearted confectioner known for her spellbinding sweets. The heart of Willow Creek, where folk of all sorts mingle, is struck by the mystery, for Mrs. Baker's treats, and the jar from which they came, were a staple of shared delight. Detective Alex, a sleuth with a mind as sharp as an elven blade, is called upon to unravel this conundrum. Armed with intellect and innate curiosity, Detective Alex traverses quirky cobblestone alleyways, peering into the lives of townspeople like young Jack, the playful boy whose laughter rings in the park and who might know more than his innocent eyes let on. The time is yesteryear's tomorrow, a period unbound by age, where tradition waltzes with whimsy. Each conversation, every clue, could be a piece of the puzzle, leading the detective to the heart of the enigma. Magic may be afoot, secrets surely are, and through the loam-scented lanes, between the turn of a page in the old library and the flicker of a candle in the wind, lies the answer to where the missing cookie jar has gone. Everyone in Willow Creek holds breath and biscuit, awaiting the moment when the jar reappears and balance is restored to their fabled lives.",
  "narrative_engineer_feedback": "The story captures Willow Creek's charm well. Could we introduce a mysterious character who adds depth to the investigation?"
}
```

## Response
* Success: Returns a JSON object with the refined background story.
* Error: Returns an error message and status code indicating the nature of the error.

## Example Response
```json
{
    "refined_background_story": "Title: The Missing Cookie Jar\n\nBackground Story: In the quaint, fantasy town of Willow Creek, nestled within the whispering forests where magic lingers like morning mist, there lies a story that melds the everyday with the enchanted. It’s a tale not of grandioresque battles or towering castles, but of a cherished cookie jar, vanished from the warm kitchen of Mrs. Baker, a kind-hearted confectioner known for her spellbinding sweets. The heart of Willow Creek, where folk of all sorts mingle, is struck by the mystery, for Mrs. Baker's treats, and the jar from which they came, were a staple of shared delight. Detective Alex, a sleuth with a mind as sharp as an elven blade, is called upon to unravel this conundrum. \n\nThe mystery deepens with the arrival of Mr. Nightshade, a reclusive figure whose silhouette has been seen fluttering through the twilight shadows of the town. While few have crossed paths with him, whispers circulate that his knowledge of ancient arts rivals the depth of the oldest tomes in Willow Creek's library. \n\nArmed with intellect, innate curiosity, and now a sliver of suspicion involving this enigmatic newcomer, Detective Alex traverses quirky cobblestone alleyways, peering into the lives of townspeople like young Jack, the playful boy whose laughter rings in the park and who might know more than his innocent eyes let on. Mr. Nightshade remains a specter on the fringes of the investigation, but his hints and half-revealed accounts of historical lore might just shed light on the curious case of the missing cookie jar.\n\nThe time is yesteryear's tomorrow, a period unbound by age, where tradition waltzes with whimsy. Each conversation, every clue, could be a piece of the puzzle, leading the detective to the heart of the enigma. Magic may be afoot, secrets surely are, and through the loam-scented lanes, between the turn of a page in the old library and the flicker of a candle in the wind, lies the answer to where the missing cookie jar has gone. Everyone in Willow Creek holds breath and biscuit, awaiting the moment when the jar reappears and balance is restored to their fabled lives."
}
```

## Handling Feedback
The narrative_engineer_feedback field is crucial for the refinement process. It should clearly communicate the modifications needed.
Feedback may address plot development, character arcs, thematic elements, or any specific area of the story.

## Usage Notes
* For an efficient response and minimal use of GPT-4 tokens, the output only contains the refined background story.