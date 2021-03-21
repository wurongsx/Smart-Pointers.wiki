## 0 什么是智能指针
	智能指针就是智能/自动化的管理指针所指向的动态资源的释放。并且可以向操控指针一样去使用。
## 1 要解决的问题
    C/C++程序的显示管理内存在为其在性能上带来一定优势，但是比较容易出错，并且在多线程程序中，由于内存管理不佳造成的问题不容易排查。显示管理内存经常会出现没有正确处理堆内存的分配与释放，从而引起程序的一系列问题。比如野指针(指针被释放仍在使用)、指针重复释放(释放已经释放过的指针)、内存泄露(指针没有释放)等。
## 2 基本原理：
    RAII规范(资源获取即初始化)处理资源：C++编程语言的一种管理资源、避免泄漏的惯用法，利用的就是C++构造的对象最终会被销毁的原则。RAII的做法是使用一个对象，在其构造时获取对应的资源，在对象生命期内控制对资源的访问，使之始终保持有效，最后在对象析构的时候，释放构造时获取的资源。(常用的lock_guard对mutex互斥锁的管理、智能指针对内存的管理等都是利用这一规范)。
## 3 C++ 中的智能指针
    包含在头文件<memory>中，分别有4个智能指针，分别为auto_ptr、unique_ptr、shared_ptr、weak_ptr。
### 3.1 auto_ptr--权限转移法(C++11已废弃)
    为了解决对象中指针的重复释放，早期C++98采用管理权转移的方式。
	即在解决对象的赋值、拷贝构造时，比如：a = b；将a的地址空间释放，然后将b.ptr的指针赋给a.ptr，最后将地址空间的管理权交付于a.ptr,并将b.ptr致null。因此，在赋值过后，将不能使用原来指针，缺点就是不能有几个指针指向同一块内存，一个智能指针只能指向一块内存。
#### 3.1.1 构造函数：构造函数提供一个裸指针构造方式
```
    explicit auto_ptr(_Ty *_Ptr = 0) 
	: _Myptr(_Ptr)
	{	// construct from object pointer
	}
```
#### 3.1.2 拷贝构造函数：支持拷贝构造，并将原auto_ptr指向清空
```
    auto_ptr(_Myt& _Right) 
		: _Myptr(_Right.release())
	{
	}
    _Ty *release()
	{	// return wrapped pointer and give up ownership
	    _Ty *_Tmp = _Myptr;
		_Myptr = 0;
		return (_Tmp);
	}
```
#### 3.1.3 析构函数:默认调用delete
```
	~auto_ptr() _NOEXCEPT
	{	// destroy the object
		delete _Myptr;
	}
```
#### 3.1.4 使用场景(不建议使用)
		(1)赋值和拷贝后后，原有auto_ptr不能访问空间了,造成程序结构混乱;
		(2)当指针做函数实参传递时，则该智能指针在函数中再不能访问;
		(3)C++11引入了右值引用后，move语义有了语法层面的支持，这给auto_ptr最初的设计理念提供了语言层面的支持，最终标准库提供了资源独占型的智能指针unique_ptr。
		(4)不支持数组和定制删除器，即不能管理对象数组(析构函数只会调用delete释放)
		管理数组会造成内存泄露,如下
```
		class CTest
		{
		public:
			CTest()
			{
				cout << "CTest" << endl;
			}
			~CTest()
			{
				cout << "~CTest" << endl;
			}
		};
		void TestAuto_ptr()
		{
			auto_ptr<CTest> p(new CTest[5]);
		}
		输出：
			CTest
			CTest
			CTest
			CTest
			CTest
			~CTest
```
### 3.2 unique_ptr(推荐使用)
	通过删除拷贝构造函数和赋值运算符的方式禁止智能指针之间的拷贝，同时提供了移动构造函数来转移智能指针内实际指针的所有权，以此实现了资源独占。
#### 3.2.1 构造函数
```
    explicit unique_ptr(pointer _Ptr)
		: _Mybase(_Ptr)
	{	// construct with pointer
		static_assert(!is_pointer<_Dx>::value,
		"unique_ptr constructed with null deleter pointer");
	}
```
#### 3.2.2 拷贝构造函数(禁止拷贝构造)
```
	unique_ptr(const _Myt&) = delete;
```
#### 3.2.3 赋值运算符重载(禁止赋值运算符)
```
	_Myt& operator=(const _Myt&) = delete;
```
#### 3.2.4 移动构造函数
```
    unique_ptr(unique_ptr&& _Right) _NOEXCEPT
		: _Mybase(_Right.release(),
			_STD forward<_Dx>(_Right.get_deleter()))
	{	// construct by moving _Right
	}
```
#### 3.2.5 移动赋值运算符重载
```
	_Myt& operator=(_Myt&& _Right) _NOEXCEPT
	{	// assign by moving _Right
		if (this != &_Right)
		{	// different, do the move
			reset(_Right.release());
			this->get_deleter() = _STD forward<_Dx>(_Right.get_deleter());
		}
		return (*this);
	}
```
#### 3.2.6 使用场景
	unique_ptr支持自定义deleter,并且支持管理数组对象
	(1)管理指针
```
	unique_ptr<CTest> p3(new CTest());				//普通写法
	unique_ptr<CTest> p4(make_unique<CTest>()); 	//推荐写法-安全且效率高
```
	(2)管理数组(支持定制删除器)
	unique_ptr为其支持数组匹配，实现数组版本的模板特化，并在构造unique_ptr单个对象时，默认删除器为default_delete，构造数组对象时，默认删除器为default_delete<_Ty[]>;并且支持自定义删除器。(附3)
```
	写法1：使用数组特化版本按默认管理数组
		unique_ptr<CTest[]> p1(new CTest[10]);
		等于：unique_ptr<CTest[], decltype(default_delete<CTest[]>())> up2(new CTest[5], default_delete<CTest[]>());
	写法2：自定义删除器管理数组,需要传入自定义删除器类型
		unique_ptr<CTest, decltype(default_delete<CTest[]>())> up4(new CTest[5], default_delete<CTest[]>());
		unique_ptr<CTest, void(*)(CTest*)> up3(new CTest[5], [](CTest *p) { delete[] p; });  
	(2)unique_ptr管理权的转移，提供移动构造函数，如下用法
		unique_ptr<CTest> p(make_unique<CTest>(6));
		unique_ptr<CTest> p2;
		//p2 = p;    				//编译出错
		p2 = std::move(p); 			//p为空,p转移至p2
```
### 3.3 shared_ptr(推荐使用)
    原理：shared_ptr的多个对象指向同一个指针（大多是new出来的空间指针），该指针使用引用计数，每使用一次，内部计数器加1，每析构一次，内部的引用计数器减1，减为0的时候，自动删除指向的堆内存，支持拷贝和赋值。
#### 3.3.1 构造函数：支持提供裸指针方式构造
```
    template<class _Ux>
	explicit shared_ptr(_Ux *_Px)
	{	// construct shared_ptr object that owns _Px
		_Resetp(_Px);
	}
```
#### 3.3.2 拷贝构造函数
```
    shared_ptr(const _Myt& _Other) _NOEXCEPT
	{	//construct shared_ptr object that owns same resource as _Other
		this->_Reset(_Other);
	}
   	template<class _Ty2>
	void _Reset(const _Ptr_base<_Ty2>& _Other)
	{	// release resource and take ownership of _Other._Ptr
		_Reset(_Other._Ptr, _Other._Rep);
	}
```
    _Reset函数将判断自己原有指针是否需要释放
#### 3.3.6 使用场景
	(1)管理指针
```
	shared_ptr<CTest> p10(new CTest());   			//普通写法
	shared_ptr<CTest> p11(make_shared<CTest>());  	//C++规范和unique_ptr一致，推荐使用
```
	(2)管理数组:和unique_ptr相比没有特化数组版本，但可以自定义删除器，使用如下
```
	(a)使用std数组对象删除器（实现见附3）
	shared_ptr<CTest> p3(new CTest[5], default_delete<CTest[]>()); 
	(b)自己定义删除器
	shared_ptr<CTest> p5(new CTest[5], [](CTest *p) { delete[] p; });
	或者：
	template< typename T >
	struct array_deleter
	{
		void operator ()(T const * p)
		{
			delete[] p;
		}
	};
	shared_ptr<CTest> p4(new CTest[5], array_deleter<CTest>());
```
### 3.4 weak_ptr
    配合shared_ptr而引入的的智能指针，是弱引用，相对于shared_ptr强引用来说的。看似就像一个观察者，观测资源的使用情况。weak_ptr可以从一个shared_ptr获取另一个weak_ptr来构造，获取资源的观察权 。 并不会引起计数加的情况，成员有use_count(),查看资源的引用计数，expired()，判断是否指向的资源被释放， 当返回为true的时候，这个资源的引用计数为0，相当于被释放，反之就没有被释放掉。lock()，返回当前分享指 针，计数器并加1.

### 部分源码
### 附2 std默认删除器源码 
```
template<class _Ty>							//单个对象删除器
struct default_delete
{	// default deleter for unique_ptr
	typedef default_delete<_Ty> _Myt;
	default_delete() _NOEXCEPT
	{	// default construct
	}
	template<class _Ty2,class = typename enable_if<is_convertible<_Ty2 *, _Ty *>::value,void>::type>
	default_delete(const default_delete<_Ty2>&) _NOEXCEPT
	{	// construct from another default_delete
	}
	void operator()(_Ty *_Ptr) const _NOEXCEPT
	{	// delete a pointer
		static_assert(0 < sizeof (_Ty),"can't delete an incomplete type");
		delete _Ptr;
	}
};
template<class _Ty>						//数组对象删除器
struct default_delete<_Ty[]>
{	// default deleter for unique_ptr to array of unknown size
	typedef default_delete<_Ty> _Myt;
	default_delete() _NOEXCEPT
	{	// default construct
	}
	template<class _Other>
	void operator()(_Other *) const = delete;
	void operator()(_Ty *_Ptr) const _NOEXCEPT
	{	// delete a pointer
		static_assert(0 < sizeof (_Ty),
			"can't delete an incomplete type");
		delete[] _Ptr;
	}
};
```
### 附2  unique_ptr模板和数组特化模板析构部分代码
```
// TEMPLATE CLASS unique_ptr SCALAR			//匹配单个对象
template<class _Ty,class _Dx>	// = default_delete<_Ty>
class unique_ptr: private _Unique_ptr_base<_Ty, _Dx,is_empty<_Dx>::value|| is_same<default_delete<_Ty>, _Dx>::value>
{	// non-copyable pointer to an object
public:
	~unique_ptr() _NOEXCEPT
		{	// destroy the object
		if (this->_Myptr != pointer())
			this->get_deleter()(this->_Myptr);
		}
};
// TEMPLATE CLASS unique_ptr ARRAY			//匹配数组对象
template<class _Ty,class _Dx>
class unique_ptr<_Ty[], _Dx> : private _Unique_ptr_base<_Ty, _Dx,is_empty<_Dx>::value|| is_same<default_delete<_Ty[]>, _Dx>::value>
	{	// non-copyable pointer to an array object
public:
	~unique_ptr() _NOEXCEPT
	{	// destroy the object
		_Delete();
	}
};
```