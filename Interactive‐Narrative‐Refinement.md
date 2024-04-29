# Refine Interactive Narrative Endpoint

## Overview
The Refine Interactive Narrative endpoint is specifically designed to refine an existing interactive narrative based on the author's feedback. It adjusts and updates narrative elements as per the feedback, while ensuring that the remaining parts of the narrative are left intact.

## Endpoint
`POST /api/refine-interactive-narrative/`

## Headers
Content-Type: application/json

## Request Body
The request body should include the current narrative along with the author's feedback:
```json
{
  "interactive_narrative": "JSON object",
  "author_feedback": "string"
}
```
## Fields
* interactive_narrative (JSON object, required): The interactive narrative content that needs to be refined.
* author_feedback (string, required): Detailed feedback from the author describing the desired changes or enhancements to the interactive narrative.

## Example Request
```json
{
  "interactive_narrative": {
  "title": "The Mysterious Book",
  "start": "startNode",
  "nodes": {
    "startNode": {
      "narrative": "You find a mysterious, ancient book in your attic. The cover is dusty and the title is indistinguishable. What do you do?",
      "decisions": [
        {
          "option": "Open the book and read it.",
          "result": "readNode"
        },
        {
          "option": "Leave it and go call a friend.",
          "result": "ignoreNode"
        }
      ]
    },
    "readNode": {
      "narrative": "You open the book. The pages begin to glow, and you are sucked into a magical world! You now stand in a mystical forest. What's your next move?",
      "decisions": [
        {
          "option": "Explore the forest.",
          "result": "exploreNode"
        },
        {
          "option": "Try to find a way back home.",
          "result": "homeNode"
        }
      ]
    },
    "ignoreNode": {
      "narrative": "You decide it's best not to tamper with unknown forces. You go to call your friend, feeling relieved but also a bit curious. What do you talk about?",
      "decisions": [
        {
          "option": "Talk about the book.",
          "result": "talkBookNode"
        },
        {
          "option": "Talk about your day.",
          "result": "talkDayNode"
        }
      ]
    },
    "exploreNode": {
      "narrative": "As you wander through the forest, you find a hidden village of elves who teach you magic. You become a powerful wizard.",
      "end": true,
      "outcome": "You live out your days in the magical world, becoming a legendary wizard."
    },
    "homeNode": {
      "narrative": "You manage to find a spell in the book that sends you back home. Safely back, you decide to hide the book somewhere safe.",
      "end": true,
      "outcome": "You keep the book hidden, occasionally pondering its mysteries, but you live a peaceful life."
    },
    "talkBookNode": {
      "narrative": "Your friend is intrigued by the book and suggests you both check it out together.",
      "end": true,
      "outcome": "Together, you discover the book's secrets safely, embarking on many small adventures."
    },
    "talkDayNode": {
      "narrative": "You spend a nice evening chatting about daily life, forgetting about the mysterious book.",
      "end": true,
      "outcome": "Life goes on as normal, but sometimes you wonder about the book."
    }
  }
},
  "author_feedback": "Add a brief character background for the protagonist to establish a personal connection with the player and enhance the sense of immersion."
}
```
## Response
The API will return the updated narrative reflecting the author's feedback:

* Success: A JSON object or string (depending on the input format) containing the updated narrative.
* Error: An error message with a status code indicating the nature of the problem.

## Example Response
```json
{
    "title": "The Mysterious Book",
    "start": "startNode",
    "nodes": {
        "startNode": {
            "narrative": "Living alone in an old family house, you've always felt a strong connection with your grandmother's tales of magic and mystery. One rainy afternoon, while looking for your grandmother's old recipes in the attic, you stumble upon a mysterious, ancient book. The cover is dusty and the title is indistinguishable. Memories of your grandmother's stories flood your mind. What do you do?",
            "decisions": [
                {
                    "option": "Open the book and read it.",
                    "result": "readNode"
                },
                {
                    "option": "Leave it and go call a friend.",
                    "result": "ignoreNode"
                }
            ]
        },
        "readNode": {
            "narrative": "You open the book. The pages begin to glow, and you are sucked into a magical world! You now stand in a mystical forest, resonating with the same wonder that your grandmother's stories always evoked. What's your next move?",
            "decisions": [
                {
                    "option": "Explore the forest.",
                    "result": "exploreNode"
                },
                {
                    "option": "Try to find a way back home.",
                    "result": "homeNode"
                }
            ]
        },
        "ignoreNode": {
            "narrative": "You decide it's best not to tamper with unknown forces, heeding the warnings from the tales your grandmother once told you. You go to call your friend, feeling relieved but also a bit curious. What do you talk about?",
            "decisions": [
                {
                    "option": "Talk about the book.",
                    "result": "talkBookNode"
                },
                {
                    "option": "Talk about your day.",
                    "result": "talkDayNode"
                }
            ]
        },
        "exploreNode": {
            "narrative": "As you wander through the forest, you discover a hidden village of elves who teach you the ways of magic. In your heart, you feel a connection with your grandmother's legacy as you become a powerful wizard.",
            "end": true,
            "outcome": "You live out your days in the magical world, becoming a legendary wizard, much like the ones from the stories you were told as a child."
        },
        "homeNode": {
            "narrative": "You manage to find a spell in the book that sends you back home. Safely back, you decide to hide the book somewhere safe, honoring your grandmother's mysterious heritage.",
            "end": true,
            "outcome": "You keep the book hidden, occasionally pondering its mysteries, living a tranquil life filled with childhood tales come to life."
        },
        "talkBookNode": {
            "narrative": "Your friend is intrigued by the mysterious book and suggests you both check it out together. The book reminds you of your grandmother's adventurous spirit.",
            "end": true,
            "outcome": "Together, you delve into the book's secrets safely, embarking on many small adventures, fulfilling a legacy of curiosity."
        },
        "talkDayNode": {
            "narrative": "You spend a nice evening chatting about daily life, forgetting about the mysterious book for a while, yet your grandmother's tales linger in the back of your mind.",
            "end": true,
            "outcome": "Life goes on as normal, but the echoes of the past and the untold stories sometimes tug at your heartstrings."
        }
    }
}
```
## Handling Errors
* Ensure that the narrative and feedback are correctly formatted and all required fields are included in the request body.
* If the feedback is too vague or general, the resulting updates may not meet the author's expectations, so be as detailed as possible.