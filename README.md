<div id="badges" align="center">

  <div id="header" align="center">
    <img src="https://skillicons.dev/icons?i=unity" width="200"/>
    <h1>โค้ดและ Assets ประกอบการสอน Unity 6.x เบื้องต้น</h1>
  </div>

  <a href="https://www.facebook.com/KongRuksiamTutorial" target="_blank">
    <img src="https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white"/>
  </a>
    <a href="https://www.udemy.com/user/kong-ruksiam/" target="_blank">
    <img src="https://img.shields.io/badge/Udemy-A435F0?style=for-the-badge&logo=Udemy&logoColor=white"/>
  </a>
    <a href="https://www.youtube.com/@KongRuksiamOfficial/store" target="_blank">
    <img src="https://img.shields.io/badge/Shopee-EE4D2D?style=for-the-badge&logo=Shopee&logoColor=white"/>
  </a>
  <a href="https://medium.com/@kongruksiam" target="_blank">
    <img src="https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white"/>
  </a>
  <a href="https://codepen.io/kongruksiamstudio" target="_blank">
    <img src="https://img.shields.io/badge/Codepen-000000?style=for-the-badge&logo=codepen&logoColor=white"/>
  </a>
  <a href="https://www.tiktok.com/@kongruksiamstudio" target="_blank">
    <img src="https://img.shields.io/badge/TikTok-000000?style=for-the-badge&logo=tiktok&logoColor=white"/>
  </a>
  <br>
  <a href="https://github.com/kongruksiamza">
    <img src="https://komarev.com/ghpvc/?username=kongruksiamza&style=flat-square&color=blue" alt="kongruksiamza"/>
  </a>
</div>

## 📚 ไฟล์ Assets ประกอบการสอน
- [AssetUnity6](https://github.com/kongruksiamza/learning-unity6/tree/d55f4f3e2266a2280e9acf875d8818890fa7bd9f/AssetUnity6)
- [Starter Assets ThirdPerson](https://assetstore.unity.com/packages/essentials/starter-assets-thirdperson-updates-in-new-charactercontroller-pa-196526)
- [Terrain Sample Asset Pack](https://assetstore.unity.com/packages/3d/environments/landscapes/terrain-sample-asset-pack-145808)
- [Fantasy Skybox](https://assetstore.unity.com/packages/2d/textures-materials/sky/fantasy-skybox-free-18353)

## 📄 โค้ด Script.cs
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
    void Start()
    {
        panel.SetActive(false);
        message.gameObject.SetActive(false);
        all_items = GameObject.FindGameObjectsWithTag("Item").Length;
    }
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

## 🎓 คอร์สเรียนที่น่าสนใจ [![Udemy](https://img.shields.io/badge/Udemy-A435F0?logo=udemy&logoColor=fff)](https://www.udemy.com/user/kong-ruksiam/)
- [หลักสูตรการพัฒนาเกมด้วยโปรแกรม Unity (Game Development)](https://www.youtube.com/playlist?list=PLltVQYLz1BMD6PnzJ9f9xQuNPZsn3Bygh)
- [สร้างเกม 3D ด้วยโปรแกรม Unity](https://www.udemy.com/course/unity-3d-game/?referralCode=F02D3B6DC87F9D3CB1CB)
- [สร้างเกม 2D ด้วยโปรแกรม Unity](https://www.udemy.com/course/unity-2d-tutorial/?referralCode=D74E1D9AA819BAA65847)
