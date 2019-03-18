## 本篇介绍如何将Unity数据持久化

### 方式一：PlayerPrefs——Unity自带的持久化方法
PlayerPrefs：它的工作原理是以键值对的形式将数据保存在文件中。

//保存A_name, m_inputField.text键值对

`PlayerPrefs.SetString("A_name", m_inputField.text);`

//读取A_name键的值，default name对应空值

`m_inputField.text = PlayerPrefs.GetString("A_name","default name");`

PlayerPrefs是一个持久化数据的字典存储格式，发现这个方法是可以保存到硬盘文件的（windows是注册表中。。），而且使用是可以跨Scene的。

### 方式二：Application.persistentDataPath——Unity提供的应用持久化数据路径

persistentDataPath：此属性用于返回一个持久化数据存储目录的路径，可以在此路径下存储一些持久化的数据文件。

例如先声明目录文件全路径：

`private string pathFile = Application.persistentDataPath + "/redapple.txt";`

实例输出的路径为：

`C:/Users/heave/AppData/LocalLow/DefaultCompany/New Unity Project/redapple.txt`

完整读写代码实例如下：

```
        private string pathFile = Application.persistentDataPath + "/redapple.txt";
        private string strIP = null;
        private string strPort = null;
        public string[] pData;//存放两个持久化数据
       //读取数据
        public bool ReadData()
        {
            bool ret = false;
            if (ReadFromFile(pathFile, 2, ref pData))
            {
                strIP = pData[0];
                strPort = pData[1];
                ret = true;
            }
            return ret;
        }
        //读取文件
        public bool ReadFromFile(string path, int length, ref string[] data)
        {
            StreamReader sr = new StreamReader(path);
            for (int i = 0; i < length; i++)
            {
                data[i] = sr.ReadLine();
            }
            sr.Close();
            return true;
        }
        //写入数据
        public bool WriteData(string strip, string strport)
        {
            bool ret = false;
            pData[0] = strip;
            pData[1] = strport;
            if (WriteToFile(pathFile, 2, pData))
            {
                ret = true;
            }
            return ret;
        }
        //写入文件
        public bool WriteToFile(string path, int length, string[] data)
        {
            StreamWriter sw = new StreamWriter(path);
            sw.Write("");
            for (int i = 0; i < length; i++)
            {
                sw.WriteLine(data[i]);
            }
            sw.Close();
            return true;
        }

```


