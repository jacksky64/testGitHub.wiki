# Welcome to the testGitHub wiki!

[code fragment](https://github.com/jacksky64/testGitHub/blob/master/testPrj/testPrj/simpleClass.cpp)

    int test() {
	std::shared_ptr<A> foo;
	std::shared_ptr<B> bar;

	bar = std::make_shared<B>();

	foo = std::dynamic_pointer_cast<A>(bar);
	auto d = std::dynamic_pointer_cast<B>(foo);
	foo = bar;

	A* aobj = new A;
	B* bobj = new B;
	aobj = bobj;

	B* cobj = dynamic_cast<B*>(aobj);

	std::cout << "foo's static  type: " << foo->static_type << '\n';
	std::cout << "foo's dynamic type: " << foo->dynamic_type << '\n';
	std::cout << "bar's static  type: " << bar->static_type << '\n';
	std::cout << "bar's dynamic type: " << bar->dynamic_type << '\n';

	return 0;
    }

