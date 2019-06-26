### 本篇介绍Navigation及NavMeshAgent的基本使用

### 一、制作可走路的地形

1.将Plane及所有地面上的障碍物体在Inspector面板置为Navigation Static状态。（最好将所有静态障碍物归于一个gameobject下，挂到plane下也可）

2."Window -> AI -> Navigation" 面板，选中Bake，点击Bake，烘焙导航场景，可以看到Plane上加了一片蓝颜色区域，这就是可移动区域。

### 二、添加NavMeshAgent组件至玩家GameObject

### 三、编写玩家移动脚本
基本代码如下：
```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.AI;//引入AI，才能操作导航系统的组件
public class PlayerMovementBangziAI : MonoBehaviour
{
    private NavMeshAgent m_NavMeshAgent;//人物身上的NavMeshAgent
    public Transform m_Transform;       //选择一个我们想要的目标Transform，这个Transform在游戏中由玩家控制position
    // Use this for initialization
    void Start()
    {
        m_NavMeshAgent = gameObject.GetComponent<NavMeshAgent>();
    }

    // Update is called once per frame
    void Update()
    {
        //方法：SetDestination(目标点位置);
        //m_NavMeshAgent.SetDestination(m_Transform.position);

        //属性：destination = 目标点位置;
        m_NavMeshAgent.destination = m_Transform.position;

        //18行代码和21行代码作用一样，都是引导目的地的位置
    }
}
```
#### 将m_Transform通过Unity实例化一个gameobject，可以在次gameobject上制作鼠标OnMouseClick()等事件脚本来获取m_Transform的position，进而控制人物的移动，等待。
_注意玩家一定要落在plane上，否侧Agent组件无法生效。_