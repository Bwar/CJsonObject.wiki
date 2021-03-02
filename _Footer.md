### 直接运行demo出现：段错误 (核心已转储)
* 在执行
`std::cout << oJson["dynamic_loading"][0]["cmd"][0]("cmd") << std::endl;`报错
* 用gdb调试定位`neb::CJsonObject::operator[] (this=0x558189197c50, uiWhich=0) at ../CJsonObject.cpp:307 `
`return(*(m_array_iter->second));`