1. Eleven kan anvende et objektorienteret programmeringssprog til at udarbejde
konsolprogrammer, der indeholder flere klasser og er i overensstemmelse med OOP
konceptet.
Du opretter klasser som repræsenterer forskellige dele at dit program. Du kan så oprette objekter af klassen og metoder. KSRIV VIDERE

2. Eleven har en grundlæggende viden om det valgte programmeringssprog/framework.
```
C# (udtales som "C-sharp") er et objektorienteret programmeringssprog, der er udviklet af Microsoft som en del af deres .NET-platform.

Det blev introduceret i 2000 og er designet til at være en moderne, sikker, og alsidig programmeringssprog.

Det er også brugt til at udvikle webapplikationer, cloud-applikationer, spil og meget mere.

C# har en syntaks, der minder om C og C++, hvilket gør det nemt for udviklere med baggrund i disse sprog at lære C#.

C# er et stærkt objektorienteret sprog, og det fremmer brugen af klasser og objekter til at organisere og strukturere kode.

En simpel måde at komme i gang med C# er at oprette konsolbaserede applikationer, hvor du kan skrive input og se output i en kommandolinje.
```

3. Eleven kan definere og designe egne klasser.

Det her er en simpel c# klasse med navn Person
```
public class Person // public
{
  public string Name { get; set; } // Egenskab (property) med navn "Name". Gør det nemt at få adgang til og indstille værdien
  public int Age { get; set; } // --.--
}

```

4. Eleven kan erklære og instantiere objekter.
```
Opretter ny instans af klassen "Person". Initialiserer den egenskaber.

Person person1 = new Person();
person1.Name = "John";
person1.Age = 30;

```

5. Eleven kan redegøre for typer af collections og kan udpege hensigtsmæssigt i forhold
til et behov.

```
List<int> numbers = new List<int>(); // Systems.Collections.Generic. Datastruktur i C# for at gemme en samling af objekter. Samling af heltal med .Add() metoden

Dictionary<string, string> dictionary = new Dictionary<string, string>(); // Systems.Collections.Generic. Det er en datastruktur, der muliggør oprettelse af en sammenkobling mellem nøgler og værdier, hvor både nøgler og værdier er strenge.
```


6. Eleven kan anvende en given kodestandard for det pågældende sprog.
```
Brug af PascalCase // PascalCase er en konvention for navngivning af identifikatorer i programmering, hvor hvert ord i navnet starter med en stor bogstav og der er ingen mellemrum eller specialtegn. Bruges normalt til navngiving af klasser i c#

Brug af camelcase // Det samme som Pascalcase bare hvor det første bogstav er altid lille og hvert navn i ordet starter med et stort bogstav. CamelCase bruges normalt til navngivning af metoder, variabler og egenskaber i C#

Brug af kommentarer // Kommentarer brugs til at dokumentere koden. Dette kan fks være beskrivelser af hvad en metode eller en klasse gør og meget mere.
```

7. Eleven kan håndtere "exception handling". 
```
Exception handling, på dansk fejlhåndtering, er en del af c#-programmering som giver bruger mulighed for at håndtere og reagere på undtagelser (exceptions) der kan opstå under kørslen af programmet. Undtagelser er uventede situationer eller fejl der kan forekomme, såsom tab af forbindelse til database, divison med nul og meget mere. I C# bruger du 'try', 'catch', 'finally' blokke til at håndtere undtagelser. 

try: Denne blok indeholder den kode, hvor en undtagelse kan forekomme. Programmet overvåger denne blok for undtagelser.

catch: Hvis en undtagelse opstår i try-blokken, kontrolleres den i catch-blokken. Her kan du lave en console.writeline som giver en besked til brugeren om at der opstået en fejl.

finally: Denne blok indeholder kode, der altid udføres, uanset om der opstår en undtagelse eller ej.
```

8. Eleven kan redegøre for OOP konceptet såsom indkapsling, polymorfi og arv.

Indkapsling: Indkapsling er et OOP-Koncept. Betydningen af indkapsling er at sikre, at "følsomme" data er skjult for brugerne, for at opnå dette skal man erklære felter/variabler som private. Give public get og set metoder, gennem egenskaber , til at få adgang til og opdatere værdien af ​​et private felt.
```
class Person
{
  private string name; // field

  public string Name   // property
  {
    get { return name; }   // get method
    set { name = value; }  // set method
  }
}
```

Polymorfi: Polymorfi betyder "mange former", og det opstår, når vi har mange klasser, der er beslægtet med hinanden ved arv. Arv lader os arve felter og metoder fra en anden klasse.
```
class Animal  // Base class (parent) 
{
  public void animalSound() 
  {
    Console.WriteLine("The animal makes a sound");
  }
}

class Pig : Animal  // Derived class (child) 
{
  public void animalSound() 
  {
    Console.WriteLine("The pig says: wee wee");
  }
}

class Dog : Animal  // Derived class (child) 
{
  public void animalSound() 
  {
    Console.WriteLine("The dog says: bow wow");
  }
}

class Program 
{
  static void Main(string[] args) 
  {
    Animal myAnimal = new Animal();  // Create a Animal object
    Animal myPig = new Pig();  // Create a Pig object
    Animal myDog = new Dog();  // Create a Dog object

    myAnimal.animalSound();
    myPig.animalSound();
    myDog.animalSound();
  }
}
```


Arv: I C# er det muligt at arve felter og metoder fra en klasse til en anden. Vi grupperer "arvebegrebet" i to kategorier:

Afledt klasse (barn) - den klasse, der arver fra en anden klasse.

Basisklasse (forælder) - klassen, der nedarves fra.

Brug : symbolet for at arve fra en klasse.

I eksemplet nedenfor Car arver klassen (underordnet) felterne og metoderne fra Vehicle klassen (forælder)

```
class Vehicle  // base class (parent) 
{
  public string brand = "Ford";  // Vehicle field
  public void honk()             // Vehicle method 
  {                    
    Console.WriteLine("Tuut, tuut!");
  }
}

class Car : Vehicle  // derived class (child)
{
  public string modelName = "Mustang";  // Car field
}

class Program
{
  static void Main(string[] args)
  {
    // Create a myCar object
    Car myCar = new Car();

    // Call the honk() method (From the Vehicle class) on the myCar object
    myCar.honk();

    // Display the value of the brand field (from the Vehicle class) and the value of the modelName from the Car class
    Console.WriteLine(myCar.brand + " " + myCar.modelName);
  }
}
```


9. Eleven kan udarbejde en applikation som gør brug af OOP konceptet.
```
using System;

// Oprettelse af en Person-klasse
public class Person
{
    public string Navn { get; set; }
    public int Alder { get; set; }

    public Person(string navn, int alder)
    {
        Navn = navn;
        Alder = alder;
    }

    public void Præsenter()
    {
        Console.WriteLine($"Hej, jeg hedder {Navn} og er {Alder} år gammel.");
    }
}

// Oprettelse af en Bil-klasse, der nedarver fra Person
public class Bil : Person
{
    public string Bilmærke { get; set; }

    public Bil(string navn, int alder, string bilmærke) : base(navn, alder)
    {
        Bilmærke = bilmærke;
    }

    public void Kør()
    {
        Console.WriteLine($"{Navn} kører sin {Bilmærke}.");
    }
}

class Program
{
    static void Main(string[] args)
    {
        // Opret en Person-objekt
        Person person = new Person("Alice", 30);

        // Opret en Bil-objekt, der er også en Person
        Bil bil = new Bil("Bob", 25, "Toyota");

        // Brug metoderne fra begge klasser
        person.Præsenter();
        bil.Præsenter();
        bil.Kør();
    }
}
```

10. Eleven kan implementere abstrakte klasser og metoder.
```
using System;

// Abstrakt klasse
public abstract class Figur
{
    public abstract double BeregnAreal(); // Abstrakt metode uden implementering

    public void VisAreal()
    {
        double areal = BeregnAreal();
        Console.WriteLine($"Areal: {areal}");
    }
}

// Konkrete underklasser
public class Rektangel : Figur
{
    public double Længde { get; set; }
    public double Bredde { get; set; }

    public Rektangel(double længde, double bredde)
    {
        Længde = længde;
        Bredde = bredde;
    }

    public override double BeregnAreal()
    {
        return Længde * Bredde;
    }
}

public class Cirkel : Figur
{
    public double Radius { get; set; }

    public Cirkel(double radius)
    {
        Radius = radius;
    }

    public override double BeregnAreal()
    {
        return Math.PI * Radius * Radius;
    }
}

class Program
{
    static void Main(string[] args)
    {
        Figur rektangel = new Rektangel(5, 10);
        Figur cirkel = new Cirkel(7);

        rektangel.VisAreal(); // Beregner og viser arealet af rektanglet
        cirkel.VisAreal();    // Beregner og viser arealet af cirklen
    }
}
```
