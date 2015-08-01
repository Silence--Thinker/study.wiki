# iOS面试题
## @property相关
### @property 后面可以有哪些修饰符？ 
   * _**strong**_：ARC下使用，相当于retain；
   * _**weak**_：相当于非对象类型的assign，与ARC下assign相比weak在赋值的对象销毁时，会自动将weak修饰属性的值至空。
   * _**retain**_：针对对象类型进行内存管理。如果对基本数据类型使用，则Xcode会直接报错。当给对象类型使用此修饰符时，setter方法会先将旧的对象属性release掉，再对新的对象进行一次赋值并进行一次retain操作。
   * _**assign**_：直接赋值，不更改索引计数。用于基本数据类型，id也可以。但是用id一旦是对象类型，当赋值对象被释放时，会导致内存泄露或者EXC_BAD_ACCESS错误。其实assign完全是可以用作对象类型的。
   * _**copy**_：先release旧值，再copy新值。复制一个对象并创建strong关联。copy的本质为复制该内存所存储的内容，重新创建一个对象赋给其相同的内容。
   * _**readwrite**_：表明这个属性是可读可写的，系统为我们创建这个属性的setter和getter方法。系统默认创建的属性就是可读可写的。
   * _**readonly**_：表明这个属性只能读不能写，系统只为我们创建一个getter方法，不会创建setter方法，setter方法可以自己写，不暴露在.h文件中。但是一般都是把私有的属性在getter方法中返回。这样做更加安全。
   * _**setter**_ 和 _**getter**_：@property(getter = getMethodName, setter = setMethodName) Object *obj;
这两个属性修饰符用于设置自定义生成的getter和setter方法名，使用之后将不再使用系统默认的setter和getter方法名。
   * _**nonatomic**_:表示是非线程安全的，使用此属性性能会提高一些。
   * **_atomic_**:原子性修饰符，线程安全。

### 在MRC下为什么delegate用的是assign 而不是retain，它们之间有什么不同？
   * 首先，delegate对于对象的引用是一种单纯的值引用，一旦delegate所指向的对象已经在内存中被释放。此时delegate就失去了意义，同时不该拥有原有对象的地址。
   * 在说说assign 首先assign做的只是简单的赋值。但是assign有自己的缺陷。如果开辟了一块内存。指针a指向了这块内存地址，后来你又把指针a赋值给了指针b，那么此时a、b都是指向这块内存地址的。请问当a不再需要这块内存，能否直接释放它？答案是否定的，因为a并不知道b是否还在使用这块内存，如果a释放了，那么b在使用这块内存的时候会引起程序crash掉。同理如果b不需要这块内存了，同样不能释放，那么不知如何去管理这块内存了。
   * 了解到1中assign的问题，那么如何解决？最简单的一个方法就是使用引用计数（reference counting），还是上面的那个例子，我们给那块内存设一个引用计数，当内存被分配并且赋值给a时，引用计数是1。当把a赋值给b时引用计数增加到 2。这时如果a不再使用这块内存，它只需要把引用计数减1，表明自己不再拥有这块内存。b不再使用这块内存时也把引用计数减1。当引用计数变为0的时候，代表该内存不再被任何指针所引用，系统可以把它直接释放掉。
   * 上面两点其实就是assign和retain的区别，_**assign就是直接赋值，不更改引用计数**_，从而可能引起1中的问题，当数据为int, float等原生类型时，可以使用assign。retain就如2中所述，使用了引用计数，retain引起引用计数加1, release引起引用计数减1，当引用计数为0时，dealloc函数被调用，内存被回收。

### 什么情况使用 weak 关键字，相比 assign 有什么不同？
   * weak 此特质表明该属性定义了一种非拥有关系(no owning relationship)，为这种属性添加新值时，设置方法即不保留新值，也不保留旧值。此特质同assign类似，然而在改改所指的对象遭到摧毁时，属性值也会清空(nil out)。
   * assign “设置方法”只会招待针对“纯量类型”(scalar type,例如CGFloat或NSInteger等）的简单赋值操作。
   * _**weak 和 assign最大的不同就是当对象催毁时，属性值是否会清空，weak会，assign不会。**_，另外weak只能用于OC对象，而assign可以用于基本数据类型(float, double, int 等)
   * weak一般用作delegate的修饰，以及一些需要引用对象的值，却没有拥有关系的情况下使用。

### 怎么用 copy 关键字？
   * copy是在你不希望a和b共享一块内存时会使用到。a和b各自有自己的内存，却拥有同样的值。
   * 这里要引入两个名词“深拷贝”和“浅拷贝”
* _**深拷贝**_：深拷贝是指源对象与拷贝对象互相独立，其中任何一个对象的改动都不会对另外一个对象造成影响。
* _**浅拷贝**_：浅拷贝是指源对象与拷贝对象共用一份实体，仅仅是引用的变量不同（名称不同）。
* 使用copy关键字就是深拷贝，而retain则是浅拷贝。
   * 平时我们使用对象之间的传值都是采用（MRC是）retain（ARC是strong） count +1的方式，这种方式的适用于当对象的某属性的值改变时，引用该对象的不同指针会同时改变，因为这两个指针指向的是同一个内存地址，
   * 但如果需求是，_**当一个指针执行的对象属性值发生改变时，不影响另一个对象，那么需要分配两个不同的内存地址，也就是说，我们就不可以采用retain关键字了，而是要采用copy 关键字，因为copy关键字会在复制时重新创建一个新的对象。**_

### 这个写法会出什么问题：@property (copy) NSMutableArray *array;
   * 如果给array赋值一个可变或者不可变的数组，array的类型都是NSArray(不可变)类型了。这样不可变类型，在进行可变操作的时候程序变回crash，即：[__NSArrayI addObject:]: unrecognized selector sent to instance 报错
* 可变类型经过了copy操作之后会变成不可变类型。
* 由此可以看出copy进行的是值的复制，并且_**复制过的数据类型会变成不可变类型**_。
在执行可变操作的时候会crash。

### 如何让自己的类用 copy 修饰符？如何重写带 copy 关键字的 setter？
   * 首先，我们要了解，使用copy关键次的特点是什么，以及在赋值的时候到底做了什么。使用copy关键词时，给属性赋值时，本质是_object =[ object copy];调用了copy，而要想类可以有copy方法，那么就得实现<NSCopying>协议。
   * 说到这里就要好好的说说了。要想让自己的类使用copy修饰符。
   * 该类要遵守<NSCopying>协议，并且实现- (id)copyWithZone:(NSZone *)zone方法。在实现- (id)copyWithZone:(NSZone *)zone方法时有三点要注意的。
* 对于父类没有实现-copyWithZone方法的情况，本类直接用 alloc来实现。
		 `Person *person = [[self class] allocWithZone:zone];`
    		 `person.name = self.name;`
* 对于父类已经实现-copyWithZone方法的情况，先调用[super copyWithZone]，再用返回的指针对本类的独有数据进行copy。
                `Father *father = [super copyWithZone:zone];`
   		`father.age = self.age;`
* 对于mutable对象，仅仅对本对象retain使得引用计数加1即可。
   * 最后NSZone这玩艺儿已经被Apple抛弃，所以NSObject的copy方法中只是传入NULL。

### @property 的本质是什么？ivar、getter、setter 是如何生成并添加到这个类中的
