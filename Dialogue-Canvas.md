The first step in the implementation of Diplomata is create a Unity UI canvas with your script calling `DiplomataManager` and `DiplomataTalkable` methods.  

The simplest way is split in three `MonoBehaviour` classes, one for the main Dialogue, one for the message box and other for the choices menu. Let's call those script `DialogueController`, `MessageBox` and `ChoicesMenu` and take a look in order.  

## DialogueController

For the main canvas, it will manage the other two classes, take a look in the code before explain:

```C#
using UnityEngine;
using LavaLeak.Diplomata;

public class DialogueController : MonoBehaviour
{
  [Header("Dialogue components references")]
  public MessageBox MessageBox;
  public ChoicesMenu ChoicesMenu;

  public void StartDialogue(DiplomataTalkable talkable)
  {
    talkable.StartTalk();
    ChoicesMenu.Init(talkable, MessageBox);
    MessageBox.Init(talkable, ChoicesMenu);

    if (talkable.choiceMenu)
    {
      ChoicesMenu.Choose();
    }
    else
    {
      MessageBox.ShowMessage();
    }
  }
}
```

Here is used the `DiplomataTalkable` method `StartTalk()` and a field called `choiceMenu` a boolean flag to know if the current message is a choice or not. The other methods are local and not created yet.  

For the `MessageBox` and `ChoicesMenu` we need create a `Init` method to set the current `talkable` and get a reference one to the other. And for each one we have a specific main method, the `Choose()` and the `ShowMessage()`.

## MessageBox

The text box of the game, it shows the current message content, let's see:

```C#
using UnityEngine;
using UnityEngine.UI;
using LavaLeak.Diplomata;

public class MessageBox : MonoBehaviour
{
  private Text text;
  private DiplomataTalkable talkable;
  private ChoicesMenu choicesMenu;

  private void Awake()
  {
    text = gameObject.GetComponentInChildren<Text>();
  }

  public void Init(DiplomataTalkable talkable, ChoicesMenu choicesMenu)
  {
    this.talkable = talkable;
    this.choicesMenu = choicesMenu;
  }

  public void ShowMessage(string content)
  {
    if (talkable != null)
    {
      if (!gameObject.activeSelf && DiplomataManager.IsTalking)
      {
        gameObject.SetActive(true);
      }
      text.text = content;
    }
  }

  private void Update()
  {
    if (DiplomataManager.IsTalking && talkable != null)
    {
      // Here use the input of your preference.
      if (Input.anyKeyDown && !choicesMenu.activeSelf)
      {
        talkable.NextMessage();
        if (talkable.choiceMenu)
        {
          gameObject.SetActive(false);
          choicesMenu.Choose();
        }
        else
        {
          ShowMessage(talkable.ShowMessageContentSubtitle());
        }
      }
    }

    if (!DiplomataManager.IsTalking && gameObject.activeSelf)
    {
      gameObject.SetActive(false);
    }
  }
}
```

Here we get the text reference from the first child gameObject, assuming that the current gameObject is just a object with a background Image.  

In the `ShowMessage()` method we use the `ShowMessageContentSubtitle()` method from the `DiplomataTalkable` to get the current message content, and in the `Update` is a example of input check to confirm if the player read the message and want to go to the next message, for that the `DiplomataTalkable` have the method `NextMessage()` and after that exists the `choiceMenu` check again to show the choices menu if necessary.  

## ChoicesMenu

The choices menu, with methods enabled just for `DiplomataCharacter`, let's see:

```C#
using System.Collections.Generic;
using LavaLeak.Diplomata;
using UnityEngine;
using UnityEngine.UI;

public class ChoicesMenu : MonoBehaviour
{
  [Header("Button to instantiate")]
  public Button Button;

  private DiplomataCharacter character;
  private MessageBox messageBox;

  private void Awake()
  {
    Button.gameObject.SetActive(false);
  }

  public void Init(DiplomataTalkable talkable, MessageBox messageBox)
  {
    if (talkable.GetType() != typeof(DiplomataInteractable))
      this.character = (DiplomataCharacter) talkable;
    this.messageBox = messageBox;
  }

  public void Choose()
  {
    if (!gameObject.activeSelf) gameObject.SetActive(true);
    List<string> choices = character.MessageChoices();
    messageBox.ShowMessage(character.GetLastMessageContent());

    foreach (string choice in choices)
    {
      GameObject choiceButton = GameObject.Instantiate(Button.gameObject);
      choiceButton.SetActive(true);
      choiceButton.transform.SetParent(transform);
      choiceButton.transform.localScale = new Vector3(1, 1, 1);
      choiceButton.GetComponentInChildren<Text>().text = choice;
      choiceButton.GetComponent<Button>().onClick.AddListener(delegate
      {
        character.ChooseMessage(choice);
        character.NextMessage();

        if (!character.choiceMenu)
        {
          messageBox.ShowMessage(character.ShowMessageContentSubtitle());
        }

        for (int j = 2; j < transform.childCount; j++)
        {
          GameObject.Destroy(transform.GetChild(j).gameObject);
        }
        gameObject.SetActive(false);
        
        if (character.choiceMenu)
        {
          Choose();
        }
      });
    }
  }
}
```

The `MessageChoices()` in the `Choose()` method returns a list with the choices strings and the `ChooseMessage()` set the choice made by the player. For that above has a foreach example where is instantiated a button with a `onClick` event for each choice item in the list.  

Those is a very basic implementation of the Diplomata dialogue, from here you can expand the scripts to fit your project needs.