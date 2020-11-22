1. __如何遍历json的key，并取其value？__

```C++
std::string strTraversingKey;
std::string strTraversingValue;
while(oJson.GetKey(strTraversingKey))
{
    if (oJson.Get(strTraversingKey, strTraversingValue))
    {
        std::cout << strTraversing << "  :  " << strTraversingValue << std::endl;
    }
}
```

&emsp;&emsp;GetKey()遍历不适用于数组，对json数组调用GetKey()将直接返回false。调用GetKey()函数循环遍历获取当前所在层次的json key，GetKey()返回false表示已取完最后一个key，下次遍历再调用GetKey()将重新从第一个key开始获取。换一种说法，GetKey()遍历json key的返回结果为：true,true,true ... true,false; true,true,true ... true,false; true,true,true ... true,false; 想要遍历多少轮完全由用户自己决定。

&emsp;&emsp;如果需要中断一次遍历并重新开始，可以调用ResetTraversing()函数重置遍历。

```C++
std::string strTraversingKey;
std::string strTraversingValue;
while(oJson.GetKey(strTraversingKey))
{
    if (strTraversingKey == "Auguest")
    {
        oJson.ResetTraversing();
        break;
    }
    if (oJson.Get(strTraversingKey, strTraversingValue))
    {
        std::cout << strTraversing << "  :  " << strTraversingValue << std::endl;
    }
}

// 因为上一个遍历中断时调用了ResetTraversing()，所以本次遍历又是从第一个key开始。如果上一个遍历中断时未调用ResetTraversing()，那这次遍历将是从上次终端的位置继续，这通常不是遍历的预期结果，因此，中断遍历时记得ResetTraversing()。
while(oJson.GetKey(strTraversingKey))
{
    if (oJson.Get(strTraversingKey, strTraversingValue))
    {
        std::cout << strTraversing << "  :  " << strTraversingValue << std::endl;
    }
}
```
&emsp;&emsp;__注意：__对Json当前层次的key进行Add()或Delete()操作，将导致当前遍历失效，下次调用GetKey()将获取key从头开始。

2. __Replace一个key时，是否需要原value类型与替换后value类型一致？__

&emsp;&emsp;Replace()函数对key进行替换，跟value类型无关。把一个value为int的替换为value为string，或将value替换为object或array都是可以的。但如非必要，建议替换后的value类型跟替换前的value类型相同。

3. __[]和()的重载有什么区别，为什么要重载这两个操作符？__

&emsp;&emsp;[]的重载是操作JsonObject或JsonArray的，为了方便一层一层往下取嵌套的json，不适用于string、int等基本json类型；()的重载是Get()系列函数的更便捷的调用，如果十分肯定key是存在的不需要通过Get()的返回值判断是否获取成功，调用()比调用Get()编码要快，不适用于操作JsonObject或JsonArray。

&emsp;&emsp;[]和()返回值是不一样的，两者不能混用。

4. __如何用CJsonObject创建类似以下二维数组？__

```json
{
    "test":[
        [{"test":1}],
        [{"test":2}]
    ]
}
```

&emsp;&emsp;CJsonObject对多层嵌套json的操作非常灵活方便，对嵌套json的生成和读取有许多种灵活用法。

```C++
neb::CJsonObject oTest;
oTest.AddEmptySubArray("test");
for (int i = 1; i < 3; ++i)
{
    neb::CJsonObject oDimension1;
    neb::CJsonObject oDimension2;
    oDimension2.Add("test", i);
    oDimension1.Add(oDimension2);
    oTest["test"].Add(oDimension1);
}
std::cout << oTest.ToString() << std::endl;
```

&emsp;&emsp;这里给出的只是其中一种写法，其他几种可以参考FAQ#5。

5. __请问一下在使用CJsonObject如何创建如下形式的数组？__

```json
{
    "employees": [
        { "firstName":"John" , "lastName":"Doe" },
        { "firstName":"Anna" , "lastName":"Smith" },
        { "firstName":"Peter" , "lastName":"Jones" }
    ]
}
```

&emsp;&emsp;这里给出三种生成上述json数组的方式：

```C++
neb::CJsonObject oJson;
oJson.AddEmptySubArray("employees");
oJson["employees"].Add(neb::CJsonObject("{\"firstName\":\"John\" , \"lastName\":\"Doe\"}"));
oJson["employees"].Add(neb::CJsonObject("{\"firstName\":\"Anna\" , \"lastName\":\"Smith\"}"));
oJson["employees"].Add(neb::CJsonObject("{\"firstName\":\"Peter\" , \"lastName\":\"Jones\"}"));
```

```C++
neb::CJsonObject oJson;
oJson.AddEmptySubArray("employees");
oJson["employees"].Add(neb::CJsonObject("{}"));
oJson["employees"][0].Add("firstName", "John");
oJson["employees"][0].Add("lastName", "Doe");
oJson["employees"].Add(neb::CJsonObject("{}"));
oJson["employees"][1].Add("firstName", "Anna");
oJson["employees"][1].Add("lastName", "Smith");
oJson["employees"].Add(neb::CJsonObject("{}"));
oJson["employees"][2].Add("firstName", "Peter");
oJson["employees"][2].Add("lastName", "Jones");
```

```C++
neb::CJsonObject oJson;
neb::CJsonObject oJohn;
neb::CJsonObject oAnna;
neb::CJsonObject oPeter;
oJohn.Add("firstName", "John");
oJohn.Add("lastName", "Doe");
oAnna.Add("firstName", "Anna");
oAnna.Add("lastName", "Smith");
oPeter.Add("firstName", "Peter");
oPeter.Add("lastName", "Jones");
oJson.AddEmptySubArray("employees");
oJson["employees"].Add(oJohn);
oJson["employees"].Add(oAnna);
oJson["employees"].Add(oPeter);
```

6. __如何尽可能地提升CJsonObject生成json的效率？__

&emsp;&emsp;CJsonObject的对象拷贝操作是将源对象ToString()后由目标对象重新Parse()，效率上会有较大损失。如果在生成json时确定源CJsonObject对象是可以修改的独立对象（并非另一个CJsonObject的子json对象）时，可用AddWithMove()/ReplaceWithMove()（C++11标准下CJsonObject提供了传递右值引用参数的Add和Replace版本）等来替代常引用参数的Add和Replace。
