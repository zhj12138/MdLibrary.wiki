# 变量和基础类型

### 算术类型

![image-20201102155708116](https://gitee.com/snow_zhao/img/raw/master/img/image-20201102155708116.png)



![image-20201102160759486](https://gitee.com/snow_zhao/img/raw/master/img/image-20201102160759486.png)

如果我们使用列表初始化且初始值存在丢失信息的风险时，编译器会报错

```cpp
int c{ld}, d = {ld}; // error
int c(ld), d = ld;  // lose data
```

声明一个变量而非定义它

```cpp
extern int i;  // 声明而非定义
int j;  // 声明并定义
```

任何包含显示初始化的声明即成为定义

```cpp
extern double pi = 3.14159;  // 定义
```

<span style='color:red;background:背景颜色;font-size:25px;font-family:华文行楷;'>变量能且仅能被定义一次，但可以被多次声明</span>

**note**: C++为标准库保留了一些名字。用户自定义的标识符中不能连续出现两个下画线，也不能以下画线紧连大写字母开头。此外，定义在函数体外的标识符不能以下画线开头。

显示的访问全局变量`::reused`

`constexpr`仅对指针有效，而与指针所指的对象无关

#### 类型别名

```cpp
typedef double wages;  // wages是double的同义词
typedef wages base, *p;  // base是double的同义词, p是double*的同义词
```

使用别名声明

```cpp
using SI = Sales_item;  // SI是Sales_item的同义词
```

注意点

```cpp
typedef char *pstring;
const pstring cstr = 0; //cstr是指向char的常量指针，指针不能变
const pstring *ps;  //ps是一个指针，指向的对象是一个指向char的常量指针
const char *cstr = 0; //与const pstring cstr=0并不相同，这一语句表明cstr是一个指向char型常量的指针,指针可以变，指针指向的对象不能变
```

#### auto

使用`auto`能在一条语句中声明多个变量，但该语句中所有变量的基本数据类型都必须一样

```cpp
auto i = 0, *o = &i;
auto sz = 0, pi= 3.14; // 错误
```

```cpp
int i = 0, &r = i;
auto a = r;  // a是一个整数，不是引用
```

`auto`一般会忽略掉顶层`const`

```cpp
const int ci = i，&cr = ci;
auto b = ci;	//b是一个整数(ci的顶层 const特性被忽略掉了)
auto c = cr;	//c是一个整数(cr是ci的别名，ci本身是一个顶层const)
const auto d = &i;	//d是一个整型指针（整数的地址就是指向整数的指针）
auto e = &ci;	//e是一个指向整数常量的指针(对常量对象取地址是一种底层const)
```

要使得推断出来的类型为顶层`const`

```cpp
const auto f = ci;
```

引用

```cpp
auto &g = ci;
```

#### decltype

```cpp
const int ci = 0，&Cj = ci;
decltype(ci) x = 0; //x的类型是 const int
decltype(ci) y = x; //y的类型是 const int&，y绑定到变量x
decltype(cj) z; //错误：z是一个引用，必须初始化
```

如果表达式的内容是解引用操作，则`decltype`将得到引用类型

![image-20201110152444066](https://gitee.com/snow_zhao/img/raw/master/img/image-20201110152444066.png)

赋值是会产生引用的一类典型表达式，引用的类型就是左值的类型

### String

![image-20201113154905075](https://gitee.com/snow_zhao/img/raw/master/img/image-20201113154905075.png)

![image-20201113155119756](https://gitee.com/snow_zhao/img/raw/master/img/image-20201113155119756.png)

`cin`读入`string`类对象会忽略开始的空白（空格符、换行符、制表符等），读到下一处空白为止

`getline(cin, line)`读入一整行：一直读到换行符为止，<span style='color:red;background:背景;font-size:25px;font-family:JetBrains Mono, 华文行楷;'>读取换行符，但不把换行符存到`string`中去</span>，该函数同样返回流参数

```c++
int main(){
	while(getline(cin, line))
		cout << line << endl;
	return 0;
}
```

`size()`函数返回的是一个`string::size_type`类型的值

<span style='color:red;background:背景;font-size:25px;font-family:JetBrains Mono, 华文行楷;'>当string对象和字符字面值以及字符串字面值混在一条语句中使用时，每个加法运算符两侧的运算对象至少有一个是string</span>

![image-20201115190629910](https://gitee.com/snow_zhao/img/raw/master/img/image-20201115190629910.png)

#### for

字符串类型可以采用`for(auto i: s)`类的语句进行遍历

要想在遍历中改变字符串中的字符，需要将循环变量设置为引用类型

### vector

`vector`是模板而非类型

`vector`能容纳绝大多数类型的对象，因为引用不是对象，所以不存在包含引用的`vector`

![image-20201115194919841](https://gitee.com/snow_zhao/img/raw/master/img/image-20201115194919841.png)

初始化

![image-20201115195442812](https://gitee.com/snow_zhao/img/raw/master/img/image-20201115195442812.png)

![image-20201115195453593](https://gitee.com/snow_zhao/img/raw/master/img/image-20201115195453593.png)

![image-20201115195903481](https://gitee.com/snow_zhao/img/raw/master/img/image-20201115195903481.png)

![image-20201115201000178](https://gitee.com/snow_zhao/img/raw/master/img/image-20201115201000178.png)

用迭代器来确定字符串非空

```cpp
string s("some string");
if(s.begin() != s.end()){  // 确保非空
	auto it = s.begin();
	*it = toupper(*it);
}
```

通过使用`iterator`和`const_iterator`来表示

#### begin和end运算符

`begin`和`end`返回的具体类型由对象是否为常量决定，如果是，返回`const_iterator`，否则返回`iterator`

```cpp
vector<int> v1;
const vector<int> v2;
auto it1 = v1.begin(); //iterator
auto it2 = v2.begin(); //const_iterator
```

`c++11`引入了`cbegin`和`cend`专门返回`const_iterator`

#### note

<span style='color:red;background:背景;font-size:25px;font-family:JetBrains Mono, 华文行楷;'>1.不能在范围for循环中向vector对象添加元素</span>

<span style='color:red;background:背景;font-size:25px;font-family:JetBrains Mono, 华文行楷;'>2.任何一种可能改变vector对象容量的操作，都会使得vector对象的迭代器失效</span>

### 数组

编译时维度应该是已知的，即<span style='color:red;background:背景;font-size:25px;font-family:JetBrains Mono, 华文行楷;'>维度必须是一个常量表达式</span>

#### 字符数组

字符串字面值的结尾处还有一个空字符`'\0'`

<span style='color:red;background:背景;font-size:25px;font-family:JetBrains Mono, 华文行楷;'>不允许将数组的内容拷贝给其他数组作为初始值，也不能用数组给其他数组赋值</span>

```cpp
int* ptrs[10]; //ptrs是含有10个整型指针的数组
int& refs[10] = /*？*/;  //错误：不存在引用的数组
int (*PArray)[10] = &arr; //PArray指向一个含有10个整数的数组
int (&arrRef)[10] = arr; //arrRef引用一个含有10个整数的数组
```

####  auto和delctype

```python
int ia[] = {0, 1, 2, 3, };
auto ia2(ia); //ia2是一个整形指针，指向ia数组的首个元素
decltype(ia) ia3 = {4, 5, 6, 7};  //ia3是一个数组
```

获取数组尾元素之后的那个元素的地址

```cpp
int *e = &ia[4];
```

**note**：在此处访问数组是可以超出一位的，但不能超出更多，在其他位置不能超出

#### begin和end

```cpp
int *beg = begin(ia);
int *lst = end(ia);
```

内置的下标运算符可以处理<span style='color:red;background:背景;font-size:25px;font-family:JetBrains Mono, 华文行楷;'>负值</span>

`string`类提供了一个名为`c_str`的成员函数

```cpp
string s("Hello world!");
const char *str = s.c_str();  //const是必要的
```

#### 使用数组初始化vector对象

```cpp
int arr[] = {0, 1, 2, 3};
vector<int> vec(begin(arr), end(arr));
```

**note:**现代C++应尽量使用vector和迭代器，避免使用内置数组和指针

#### 使用范围for语句处理多维数组

```cpp
for(auto &row: a){
    for(auto &col: row){
        col = cnt;
        ++cnt;
    }
}
```

<span style='color:red;background:背景;font-size:25px;font-family:JetBrains Mono, 华文行楷;'>外层的&是必要的，这是为了避免数组被自动转成指针</span>

#### 类型别名简化多维数组的指针

```cpp
using int_array = int[4];
//or
typedef int int_array[4];
```

C++11新标准允许使用花括号括起来的初始值列表作为赋值语句的右侧运算对象。

```cpp
int k = 0;
k = {3.14}; //error:不允许窄化转换
vector<int> vi;
vi = {0, 1, 2, 3, 4};
```

<span style='color:red;background:背景;font-size:25px;font-family:JetBrains Mono, 华文行楷;'>除非必须，否则不适用递增递减运算符的后置版本</span>

#### 位运算

`char`类型将先提升为`int`类型

#### sizeof

![image-20201116170017677](https://gitee.com/snow_zhao/img/raw/master/img/image-20201116170017677.png)

![image-20201116170029649](https://gitee.com/snow_zhao/img/raw/master/img/image-20201116170029649.png)



#### 运算符优先级

![image-20201116170507603](https://gitee.com/snow_zhao/img/raw/master/img/image-20201116170507603.png)

![image-20201116170522397](https://gitee.com/snow_zhao/img/raw/master/img/image-20201116170522397.png)

`static_cast<type>variable `

```cpp
const char* pc;
char*p = const_cast<char*>(pc);//正确：但是通过p写值是未定义的行为
```

<span style='color:red;background:背景;font-size:25px;font-family:JetBrains Mono, 华文行楷;'>const_cast能改变表达式的常量属性，但不能改变表达式的类型</span>

