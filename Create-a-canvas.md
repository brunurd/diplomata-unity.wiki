The first step in the implementation of Diplomata is create a Unity UI canvas with your script calling `DiplomataManager` and `DiplomataTalkable` methods.  

The simplest way is split in three `MonoBehaviour` classes, one for the main Dialogue, one for the message box and other for the choices menu. Let's call those script `DialogueController`, `MessageBox` and `ChooseMenu` and take a look in order.  

## DialogueController

For the main canvas, it will manage the other two classes, take a look in the code before explain:

```C#
using UnityEngine;
using LavaLeak.Diplomata;

public class DialogueController : MonoBehaviour
{
  [Header("Dialogue components references")]
  public MessageBox MessageBox;
  public ChooseMenu ChooseMenu;

  public void StartDialogue(DiplomataTalkable talkable)
  {
    talkable.StartTalk();
    ChooseMenu.Init(talkable, MessageBox);
    MessageBox.Init(talkable, ChooseMenu);

    if (talkable.choiceMenu)
    {
      ChooseMenu.Choose();
    }
    else
    {
      MessageBox.ShowMessage();
    }
  }
}
```

Here is used the `DiplomataTalkable` method `StartTalk()` and a field called `choiceMenu` a boolean flag to know if the current message is a choice or not. The other methods are local and not created yet.  

For the `MessageBox` and `ChooseMenu` we need create a `Init` method to set the current `talkable` and get a reference one to the other. And for each one we have a specific main method, the `Choose()` and the `ShowMessage()`.

## MessageBox

The text box of the game, it shows the current message content, let's see:

```C#
using UnityEngine;
using LavaLeak.Diplomata;

public class MessageBox : MonoBehaviour
{
  private Text text;
  private DiplomataTalkable talkable;
  private ChooseMenu chooseMenu;

  private void Awake()
  {
    text = gameObject.GetComponentInChildren<Text>();
  }

  public void Init(DiplomataTalkable talkable, ChooseMenu chooseMenu)
  {
    this.talkable = talkable;
    this.chooseMenu = chooseMenu;
  }

  public void ShowMessage()
  {
    if (talkable != null)
    {
      if (!gameObject.activeSelf && DiplomataManager.IsTalking) gameObject.SetActive(true);
      text.text = talkable.ShowMessageContentSubtitle();
    }
  }

  private void Update()
  {
    if (DiplomataManager.IsTalking && talkable != null)
    {
      // Here use the input of your preference.
      if (Input.anyKeyDown)
      {
        talkable.NextMessage();
        if (talkable.choiceMenu)
        {
          gameObject.SetActive(false);
          chooseMenu.Choose();
        }
        else
        {
          ShowMessage();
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