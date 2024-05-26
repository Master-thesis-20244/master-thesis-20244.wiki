# Analyze Narrative Space Coherence Endpoint

## Overview
The Analyze Narrative Space Coherence endpoint evaluates the coherence and logical flow of n narrative space. It analyzes the narrative's content to identify inconsistencies and gaps in the plot, character development, and other elements of a narrative space. 

## Endpoint
`POST /api/analyze_narrative_coherence/`

## Headers
Content-Type: application/json

## Request Body

Submit the narrative content to be analyzed for coherence:

```json
{
  "interactive_narrative": "JSON object",
  "narrative_space_structure_description": "string",
  "coherence_analysis_output_structure": "JSON"
}
```
## Fields
* interactive_narrative (JSON object, required): A structured JSON object containing the narrative space.
* narrative_space_structure_description (string, optional): A description of the narrative rules and relationships between different elements in the narrative space. By providing these details in text form, the language model can more effectively grasp how different parts of the narrative connect, making the most of its ability to process text.
* coherence_analysis_output_structure (JSON object, optional): An optional JSON object that defines the output structure of the coherence analysis. 

If **narrative_space_structure_description** or **coherence_analysis_output_structure** are not provided through the API, the system will use its own stored structures for these components.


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
  "narrative_space_structure_description": "Every narrative must define a start node as the entry point. Each narrative point must be encapsulated in a node with a unique ID. Every node must include a narrative key with a descriptive text of the scenario. Nodes must provide decision points with option and result keys, except for ending nodes. Ending nodes should be marked with an end flag set to true and include an outcome key describing the narrative conclusion."
}

```
## Response
The API will return the updated narrative reflecting the narrative engineer's feedback:

* Success: A JSON object or string (depending on the coherence_analysis_output_structure) containing the coherence analysis.
* Error: An error message with a status code indicating the nature of the problem.

## Example Response
```json
{
    "suggestions": [
        {
            "Type": "Detail",
            "Description": "There is no character background information provided for the protagonist.",
            "ImprovementSuggestion": "Add a brief character background for the protagonist to establish a personal connection with the player and enhance the sense of immersion."
        },
        {
            "Type": "Interconnectivity",
            "Description": "The 'ignoreNode' leads to two disparate outcomes without explaining the significance of choosing to talk about the book or talking about the day.",
            "ImprovementSuggestion": "Provide some narrative consequences or developments based on the player's choice between discussing the book or day-to-day events to improve plot connectivity."
        },
        {
            "Type": "Interconnectivity",
            "Description": "The decision to 'Explore the forest.' leads directly to becoming a powerful wizard without showing progression.",
            "ImprovementSuggestion": "Introduce intermediate steps or challenges that the player must overcome to become a wizard, thus adding depth to the magical journey."
        },
        {
            "Type": "Language",
            "Description": "There are no identified syntactical issues, but the narrative's brevity might not engage the player fully.",
            "ImprovementSuggestion": "Expand on the narrative descriptions, dialogues, and decision impacts to enrich the storytelling and provide more vivid and compelling content."
        },
        {
            "Type": "Consistency",
            "Description": "The book's nature and powers are not consistently explored in the narrative transitions.",
            "ImprovementSuggestion": "Ensure that each narrative thread offers more information about the book's mysteries, creating a consistent thread that ties all endings back to the initial discovery."
        }
    ]
}

```
## Utilizing Analysis Results
The results from the coherence analysis can be used to refine and improve the narrative structure. Each suggestion provided by the analysis aims to enhance different aspects of your narrative, from filling in plot gaps to deepening character development.

## Applying Suggestions to the Narrative
You can apply the suggested improvements directly to your narrative space, by using [refine-interactive-narrative](AIFictioneer/wiki/refine-interactive-narrative) API endpoint.