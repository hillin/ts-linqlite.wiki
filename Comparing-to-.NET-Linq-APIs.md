# Query Expressions #

.NET Linq Method | Overload | ts-linqlite Equivalent | Comments
-----------------|----------|------------------------|----------------------------
[`Aggregate`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Aggregate__1_System_Collections_Generic_IEnumerable___0__System_Func___0___0___0__) |  | `aggregate`
[`Aggregate`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Aggregate__2_System_Collections_Generic_IEnumerable___0____1_System_Func___1___0___1__) | with seed | `aggregateWithSeed`
[`Aggregate`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Aggregate__3_System_Collections_Generic_IEnumerable___0____1_System_Func___1___0___1__System_Func___1___2__) | with seed and result selector | n/a 
[`All`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_All__1_System_Collections_Generic_IEnumerable___0__System_Func___0_System_Boolean__) |  | `all` | [5]
[`Any`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Any__1_System_Collections_Generic_IEnumerable___0__) | +1 overload | `any` | [5]
[`Append`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Append__1_System_Collections_Generic_IEnumerable___0____0_) |  | `append` | [10]
[`AsEnumerable`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_AsEnumerable__1_System_Collections_Generic_IEnumerable___0__) |  | n/a | [6]
[`Average`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Average_System_Collections_Generic_IEnumerable_System_Decimal__) | +19 overloads | `average`
[`Cast`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Cast__1_System_Collections_IEnumerable_) |  | `assertType` | [7]
[`Concat`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Concat__1_System_Collections_Generic_IEnumerable___0__System_Collections_Generic_IEnumerable___0__) |  | `concat`
[`Contains`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Contains__1_System_Collections_Generic_IEnumerable___0____0_) | +1 overload | `contains`
[`Count`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Count__1_System_Collections_Generic_IEnumerable___0__) | +1 overload | `count`
[`DefaultIfEmpty`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_DefaultIfEmpty__1_System_Collections_Generic_IEnumerable___0__) |  | `undefinedIfEmpty` | [8]
[`DefaultIfEmpty`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_DefaultIfEmpty__1_System_Collections_Generic_IEnumerable___0____0_) | with default value | `defaultIfEmpty`
[`Distinct`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Distinct__1_System_Collections_Generic_IEnumerable___0__) | +1 overload | `distinct`, `distinctHash` | [1]
[`ElementAt`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_ElementAt__1_System_Collections_Generic_IEnumerable___0__System_Int32_) |  | `elementAt`
[`ElementAtOrDefault`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_ElementAtOrDefault__1_System_Collections_Generic_IEnumerable___0__System_Int32_) |  | `elementAtOrUndefined` | [8]
[`Except`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Except__1_System_Collections_Generic_IEnumerable___0__System_Collections_Generic_IEnumerable___0__) | +1 overload  | `except`, `exceptHash` | [1]
[`First`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_First__1_System_Collections_Generic_IEnumerable___0__) | +1 overload  | `first`
[`FirstOrDefault`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_FirstOrDefault__1_System_Collections_Generic_IEnumerable___0__) | +1 overload  | `firstrOrUndefined` | [8]
[`GroupBy`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_GroupBy__2_System_Collections_Generic_IEnumerable___0__System_Func___0___1__) |  | `groupBy`, `groupByHash` | [1]
[`GroupBy`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_GroupBy__2_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Collections_Generic_IEqualityComparer___1__) | with key equality comparer | `groupBy`
[`GroupBy`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_GroupBy__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0___2__) | with element selector | `groupBy`, `groupByHash` | [1]
[`GroupBy`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_GroupBy__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___0___2__System_Collections_Generic_IEqualityComparer___1__) | with element selector and key equality comparer | `groupBy`
[`GroupBy`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_GroupBy__3_System_Collections_Generic_IEnumerable___0__System_Func___0___1__System_Func___1_System_Collections_Generic_IEnumerable___0____2__) | +3 overloads with result selector | n/a
[`GroupJoin`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_GroupJoin__4_System_Collections_Generic_IEnumerable___0__System_Collections_Generic_IEnumerable___1__System_Func___0___2__System_Func___1___2__System_Func___0_System_Collections_Generic_IEnumerable___1____3__) | +1 overload  | `groupJoin`
[`Intersect`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Intersect__1_System_Collections_Generic_IEnumerable___0__System_Collections_Generic_IEnumerable___0__) | +1 overload  | `intersect`
[`Join`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Join__4_System_Collections_Generic_IEnumerable___0__System_Collections_Generic_IEnumerable___1__System_Func___0___2__System_Func___1___2__System_Func___0___1___3__) | +1 overload  | `join`
[`Last`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Last__1_System_Collections_Generic_IEnumerable___0__) | +1 overload  | `last` | [2]
[`LastOrDefault`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_LastOrDefault__1_System_Collections_Generic_IEnumerable___0__) | +1 overload  | `lastOrUndefined` | [2] [8]
[`LongCount`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_LongCount__1_System_Collections_Generic_IEnumerable___0__) | +1 overload  | `count`
[`Max`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Max_System_Collections_Generic_IEnumerable_System_Decimal__) | +21 overloads | `max`
[`Min`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Min_System_Collections_Generic_IEnumerable_System_Decimal__) | +21 overloads | `min`
[`OfType`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_OfType__1_System_Collections_IEnumerable_) |  | `ofType` | [3]
[`OrderBy`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_OrderBy__2_System_Collections_Generic_IEnumerable___0__System_Func___0___1__) | +1 overload  | `orderBy`
[`OrderByDescending`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_OrderByDescending__2_System_Collections_Generic_IEnumerable___0__System_Func___0___1__) | +1 overload  | `orderByDescending`
[`Prepend`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Prepend__1_System_Collections_Generic_IEnumerable___0____0_) |  | `prepend` | [10]
[`Reverse`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Reverse__1_System_Collections_Generic_IEnumerable___0__) |  | `reverse`
[`Select`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Select__2_System_Collections_Generic_IEnumerable___0__System_Func___0___1__) | +1 overload  | `select`
[`SelectMany`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_SelectMany__2_System_Collections_Generic_IEnumerable___0__System_Func___0_System_Collections_Generic_IEnumerable___1___) | +3 overloads | `selectMany`
[`SequenceEqual`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_SequenceEqual__1_System_Collections_Generic_IEnumerable___0__System_Collections_Generic_IEnumerable___0__) | +1 overload  | `sequenceEqual`
[`Single`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Single__1_System_Collections_Generic_IEnumerable___0__) | +1 overload  | `single`
[`SingleOrDefault`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_SingleOrDefault__1_System_Collections_Generic_IEnumerable___0__) | +1 overload  | `singleOrUndefined` | [8]
[`Skip`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Skip__1_System_Collections_Generic_IEnumerable___0__System_Int32_) |  | `skip`
[`SkipWhile`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_SkipWhile__1_System_Collections_Generic_IEnumerable___0__System_Func___0_System_Boolean__) | +1 overload  | `skipWhile`
[`Sum`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Sum_System_Collections_Generic_IEnumerable_System_Decimal__) | +19 overloads | `sum`
[`Take`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Take__1_System_Collections_Generic_IEnumerable___0__System_Int32_) |  | `take`
[`TakeWhile`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_TakeWhile__1_System_Collections_Generic_IEnumerable___0__System_Func___0_System_Boolean__) | +1 overload  | `takeWhile`
[`ThenBy`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_ThenBy__2_System_Linq_IOrderedEnumerable___0__System_Func___0___1__) | +1 overload  | `thenBy`
[`ThenByDescending`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_ThenByDescending__2_System_Linq_IOrderedEnumerable___0__System_Func___0___1__) | +1 overload  | `thenByDescending`
[`ToArray`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_ToArray__1_System_Collections_Generic_IEnumerable___0__) |  | `toArray`
[`ToDictionary`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_ToDictionary__2_System_Collections_Generic_IEnumerable___0__System_Func___0___1__) | +3 overloads | `toMap` | [4]
[`ToList`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_ToList__1_System_Collections_Generic_IEnumerable___0__) |  | `toArray`
[`ToLookup`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_ToLookup__2_System_Collections_Generic_IEnumerable___0__System_Func___0___1__) | +3 overloads | `toLookup` | [4]
[`Union`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Union__1_System_Collections_Generic_IEnumerable___0__System_Collections_Generic_IEnumerable___0__) | +1 overload  | `union`
[`Where`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Where__1_System_Collections_Generic_IEnumerable___0__System_Func___0_System_Boolean__) | +1 overload  | `where`
[`Zip`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Zip__3_System_Collections_Generic_IEnumerable___0__System_Collections_Generic_IEnumerable___1__System_Func___0___1___2__) |  | `zip`

# Sequence Generators #
.NET Linq Method | Overload | ts-linqlite Equivalent | Comments
-----------------|----------|------------------------|----------------------------
[`Range`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Range_System_Int32_System_Int32_) | | `ISequence.range` |
[`Repeat`](https://docs.microsoft.com/en-us/dotnet/core/api/system.linq.enumerable#System_Linq_Enumerable_Repeat__1___0_System_Int32_) | | `ISequence.repeat` |

# Additional APIs #

ts-linqlite Method | .NET Equivalent | Comments
-------------------|-----------------|----------------------------
`ISequence<T>.foreach` | [`List<T>.ForEach`](https://docs.microsoft.com/en-us/dotnet/core/api/system.collections.generic.list-1#System_Collections_Generic_List_1_ForEach_System_Action__0__) | [9]
`withMin` | n/a |
`withMax` | n/a |
`allEquals` | n/a |

# Comments
[1]: A variant with a `-Hash` postfix is also provided, which use a `Hash<T>` to calculate the hash values, instead of using a `EqualityComparer<T>`. The hash variant is generally faster than the comparer variant.

[2]: These methods have special treatment for arrays, which will be iterate from tail to head, in order to improve performance.

[3]: Unlike .NET's counter part, ts-linqlite's `ofType` requires the constructor function of target type to be passed in, as well as the generic parameter, in order to determine element's type.

[4]: Due to limitation of implementation, unlike .NET's counter part, `toMap` and `toLookup` accepts only string keys.

[5]: Unlike .NET's counter part, `all` and `any` also provide element index in the predicate function.

[6]: Make no sense in Typescript.

[7]: As cast is actually type assertion in Typescript, this API is also named `assertType` rather than `cast`.

[8]: These methods return `undefined` when corresponding action fails,  rather than `default(T)` in .NET Linq API.

[9]: This method is added because Javascript's array has it too, although it is not existed in .NET Framework's `Enumerable` class and [opposed by Eric Lippert](https://blogs.msdn.microsoft.com/ericlippert/2009/05/18/foreach-vs-foreach/).

[10]: Added in .NET Core.