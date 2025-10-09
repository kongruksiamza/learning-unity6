## โค้ด Script.cs

```
using TMPro;
using UnityEngine;
using UnityEngine.InputSystem;

public class MyScript : MonoBehaviour
{
    public GameObject panel;
    public TextMeshProUGUI message;
    public TextMeshProUGUI display_items;

    //item count
    int all_items = 0;
    int current_items = 0;
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        panel.SetActive(false);
        message.gameObject.SetActive(false);
        all_items = GameObject.FindGameObjectsWithTag("Item").Length;
    }

    // Update is called once per frame
    void Update()
    {
        display_items.text = "Items : "+current_items+"/"+all_items;

        if (current_items==all_items)
        {
            message.gameObject.SetActive(true);
            message.text = "Mission Complete!!!";
        }
    }

    private void OnCollisionEnter(Collision obj)
    {
        if (obj.gameObject.CompareTag("Electric"))
        {
            panel.SetActive(true);
        }
    }

    private void OnCollisionExit(Collision obj)
    {
        if (obj.gameObject.CompareTag("Electric"))
        {
            panel.SetActive(false);
        }
    }

    private void OnTriggerEnter(Collider obj)
    {
        if (obj.gameObject.CompareTag("Item"))
        {
            message.gameObject.SetActive(true);
        }
    }

    private void OnTriggerStay(Collider obj)
    {
        if (obj.gameObject.CompareTag("Item"))
        {
            if (Keyboard.current.eKey.isPressed)
            {
                Destroy(obj.gameObject);
                message.gameObject.SetActive(false);
                current_items++;
            }
        }
    }

    private void OnTriggerExit(Collider obj)
    {
        if (obj.gameObject.CompareTag("Item"))
        {
            message.gameObject.SetActive(false);
        }
    }
}


```
