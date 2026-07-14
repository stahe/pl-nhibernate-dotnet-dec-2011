# Wprowadzenie do frameworka NHibernate dla platformy .NET

[Wprowadzenie do frameworka NHibernate dla platformy .NET (2011)](https://stahe.github.io/pl-nhibernate-dotnet-dec-2011/)

Niniejsze repozytorium stanowi część kursu wprowadzającego do **NHibernate**, przedstawianego jako odpowiednik frameworku **Hibernate** dla języka Java w środowisku .NET. Dokument zawiera zwięzły przegląd wykorzystania **ORM** (*Object Relational Mapper*) w ekosystemie .NET.

## Przegląd

ORM to zbiór bibliotek, dzięki którym aplikacja korzystająca z bazy danych może ją edytować **bez konieczności jawnego pisania zapytań SQL** oraz **bez uzależnienia od specyficznych cech używanego systemu zarządzania bazami danych (DBMS)**.

Niniejszy dokument stanowi **zwięzłe wprowadzenie** do NHibernate. W celu pogłębienia wiedzy dokument ten poleca następujące pozycje:

- **NHibernate in Action**
- **Autor**: Pierre-Henri Kuaté
- **Wydawca**: Manning
- **ISBN-13**: 978-1932394924

## Poziom i wymagania

W skali **początkujący / średniozaawansowany / zaawansowany** niniejszy dokument plasuje się na poziomie **średniozaawansowanym**.

Aby zrozumieć niniejszy dokument, należy spełnić kilka wymagań, w tym:

1. **C# 2008**  
   *Znajomość języka programowania C# w wersji 3.0 z frameworkiem .NET 3.5*

2. **Spring IoC dla .NET**  
   Wprowadzenie do podstawowych zasad **odwrócenia kontroli (IoC)** oraz **wstrzykiwania zależności (Dependency Injection)** przy użyciu **Spring.NET**

Na początku niektórych akapitów dokument zawiera również wskazówki dotyczące lektury, które odnoszą się do tej wymaganej wiedzy wstępnej.

## Wykorzystane narzędzia

Studium przypadku opiera się na narzędziach dostępnych bezpłatnie w Internecie, w wersjach wymienionych w **grudniu 2011 r.**:

- **NHibernate 3.2**
- **Spring.NET 1.3.2**  
  Wykorzystane tutaj biblioteki ułatwiające korzystanie z NHibernate
- **log4net 1.2.10**  
  Framework do logowania używany przez NHibernate
- **NUnit 2.5**  
  Framework do testów jednostkowych, odpowiednik JUnit dla platformy .NET
- **Sterownik ADO.NET 6.4.4 dla MySQL 5**

## Cel kursu

Celem tego kursu jest przedstawienie podstaw **NHibernate** w kontekście .NET poprzez pokazanie, w jaki sposób można uprościć dostęp do danych dzięki podejściu obiektowemu, z wykorzystaniem dodatkowych narzędzi do konfiguracji, logowania i testowania.

