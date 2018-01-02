## Material
* Courses:
  * [Coursera: Scala Fundaments](https://www.coursera.org/learn/progfun1)
* Books: 
  * Scala by Example
* Links:

## Topics
### Issues because of Java
Scala has different naming conventions:

     def foo: Foo        //Foo getFoo() in Java
     def foo_=(foo: Foo)  //void setFoo(Foo foo) in Java
   
Due to Java interoperability, `@BeanProperty` annotation was introduced: `@BeanProperty var foo: Foo = _`

### Underscore
http://ananthakumaran.in/2010/03/29/scala-underscore-magic.html
 Haskell uses `_` in a few places to act as a "wildcard/not-specified value"
 In Scala, the `*` is a valid identifier. One could write. Example: `val * = "trollin'"   println(*)`
 `*` is also valid in Lisp. In Scala `*` is a operator, i.e., is a function (me: hence make sense be a valid identifier)
Example:
    `val songTitles = List("Lay My Soul to Waste", "Shallow Grave", "Killer by Night", "Cold Dark Mourning")
	//passing anonymous function (String => String) to map
	songTitles.map(t => t.toLowerCase)                                                              
	//same using placeholder syntax:
	songTitles.map(_.toUpperCase)
	
	List(1, 2, 3) map (_ + 2)  // Placeholder syntax
	List(1, 2, 3) foreach println _  //Partially applied functions

	def matchTest(x: Int): String = x match {
		 case 1 => "one"
		 case 2 => "two"
		 case _ => "anything other than one and two"
	 }

	 expr match {
		 case List(1,_,_) => " a list with three element and the first element is 1"
		 case List(_*)  => " a list with zero or more elements "
		 case Map[_,_] => " matches a map with any key type and any value type "
		 case _ =>
	 }

	 List(1,2,3,4,5).foreach(print(_))
	 // Doing the same without underscore: 
	 List(1,2,3,4,5).foreach( a => print(a)	

      val nums = List(1,2,3,4,5,6,7,8,9,10)
	nums filter (_ % 2 == 0)
	nums reduce (_ + _)
	nums.exists(_ > 5)
	nums.takeWhile(_ < 8)
		
	class Test {
		def fun = {
			// Some code
		}
		val funLike = fun _  //assign function
	}

### Operations Collections
http://www.brunton-spall.co.uk/post/2011/12/02/map-map-and-flatmap-in-scala/
https://infoscience.epfl.ch/record/176887/files/DeprecatingObservers2012.pdf
https://gist.github.com/manjuraj/8c767ac4d6814be2813e

- Given a List(1,2,3,4,5,6,7,8,9,10) get a list with even numbers and multiply * 2 

	list.collect{//filter and map, and use partial functions
	  case x if x % 2 == 0 => x*2
	}
	
	list.flatMap{ //better especially in situations where the condition is more complex and not suitable as a guard condition.
	  case x if x % 2 == 0 => Some(x*2)
	  case x => None
	}
	
	list.withFilter(_ % 2 == 0).map(_ * 2)
	//or
	list.withFilter(x => x % 2 == 0).map(x => x*2)	
	
	
	for (x <- list if x % 2 == 0) yield x*2
	
	list.filter(x % 2 == 0 =>).map(x => x*2)	
	list.filter{ case x if x % 2 == 0 => true; case _ => false }.map(x => x*2)	
	
	
signatures:
		xs.filter(p).map(f)
		xs.collect{ case x if p(x) => f(x) }
		
		
- flatMap

	xs.flatMap(x => if (p(x)) Some(f(x)) else None)
		
- 
List("hello", 1, true, "world").filter(_.isInstanceOf[String]).map(identity)
List("hello", 1, true, "world") collect { case s: String => s } //because use partial functions
List("hello", 1, true, "world") flatMap {   
	case t: String => Some(t)   
	case  => None
}	


### Operations

List(10, 5, 8, 1, 7).sortWith(_ < _) // res1: List[Int] = List(1, 5, 7, 8, 10)
List(10, 5, 8, 1, 7).sortWith(_ > _) // res2: List[Int] = List(10, 8, 7, 5, 1)
List("banana", "pear", "apple", "orange").sortWith(_.length < _.length) // res5: List[java.lang.String] = List(pear, apple, banana, orange)

val dudes = List(new Person("Matheus"), new Person("John"), new Person("Luiz"), new Person("Florencia")) //Person don't extends Ordered trait
val sortedDudes = dudes.sortWith(_.name < _.name) //calling dudes.sorted gives error
val sortedDudes = dudes.sorted //valid when Person implements compare method of extended Ordered[Person] trait

Use collect to keep only the values that match the pattern you desire:
	`parsedData collect { case Success(x) => x }`

This will also work, though I don't think it's quite as clear:
	`parsedData.flatMap(_.toOption)`


### Partial functions
Lift Usages
	https://stackoverflow.com/questions/17965059/what-is-lifting-in-scala
	
lift:  

        PartialFunction[A, B]	=> Function[A, Option[B]]
	Seq(1,2,3).lift(2)
	Option[Int] = Some(3)

	Seq(1,2,3).lift(22)
	Option[Int] = None
 
	Seq(1,2,3).lift(2).getOrElse(-1)
	Int = 3

	Seq(1,2,3).lift(22).getOrElse(-1)
	Int = -1
 
 
 Example:
	scala> val pf: PartialFunction[Int, Boolean] = { case i if i > 0 => i % 2 == 0}
	pf: PartialFunction[Int,Boolean] = <function1>

	scala> pf.lift
	res1: Int => Option[Boolean] = <function1>

	scala> res1(-1)
	res2: Option[Boolean] = None

	scala> res1(1)
	res3: Option[Boolean] = Some(false)
	
	
	
	val pets = List("cat", "dog", "frog")
	scala> pets.lift(0)
	res17: Option[java.lang.String] = Some(cat)
	scala> pets.lift(42)
	res18: Option[java.lang.String] = None
	
	scala> pets.lift(0) map ("I love my " + _) getOrElse ""
	res19: java.lang.String = I love my cat
	scala> pets.lift(42) map ("I love my " + _) getOrElse ""
	res20: java.lang.String = ""
	
	scala> val pets = List("cat", "dog", "frog")
	pets: List[String] = List(cat, dog, frog)

	scala> val maybePet = pets lift _
	maybePet: Int => Option[String] = <function1>

	scala> maybePet(0)
	res134: Option[String] = Some(cat)

	scala> maybePet(42)
	res135: Option[String] = None
	
	
### Typing
	Not all scala types can be null. In particular, Any has two children, AnyRef and AnyVal. AnyRef can handle null types. AnyVal types could be primitives on the JVM and therefore cannot be null. The implicit is a delayed type-check that allows Option[String] to use orNull but not Option[Int].
	Note: This dichotomy of Int being boxed/unboxed object/primitive has very strange manifestations in Scala, such as null.asInstanceOf[Int] == 0 // true.
		event this works xD: null.asInstanceOf[Nothing] //NPE

	
 Self types: ...
 Traits and selftypes: https://stackoverflow.com/questions/1990948/what-is-the-difference-between-self-types-and-trait-subclasses
 Dependency injection: http://jonasboner.com/real-world-scala-dependency-injection-di/   https://coderwall.com/p/t_rapw/cake-pattern-in-scala-self-type-annotations-explicitly-typed-self-references-explained

 Higher kinded type: https://stackoverflow.com/questions/6246719/what-is-a-higher-kinded-type-in-scala
 
 
 ### Covariance contravariance
	"+" and "-" mean covariant and contravariant types respectively. In short, it means that:

	PartialFunction[-A1, +B1] <: PartialFunction[-A2, +B2] only if A1 :> A2 and B1 <: B2, where  <: is subtyping relationship.

	"-" usually applied for input parameters, "+" for output - in C# they even use respective keywords in and out. There is also some more primitive generic variance support in Java built up on existential types - actually you can do it using _ <: SomeType (covariance) or abstract type members type T <: SomeType in Scala as well.

	Without modifiers PartialFunction[A1, B1] would have no direct relationship to a PartialFunction[A2, B2] (in other words, it would be invariant).
	
 
### SBT
- % use specific version :
  %% use defined scala version: 
Workaround to conflicts:
	"com.holdenkarau" %% "spark-testing-base" % "1.6.3_0.4.7" exclude("org.scalatest", s"scalatest_${scalaBinaryVersion.value}")


