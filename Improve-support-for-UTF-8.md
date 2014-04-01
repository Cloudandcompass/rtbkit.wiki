Support for utf8 is lacking in RTBkit and needs to be improved. This document proposes a solution to this and hopes to open up the discussion.

# Current Status

Currently, only plain ascii strings are stored in the `std::string` class while utf8 strings are stored in the `Utf8String` class. So far, the strategy was to maximize the usage of `std::string` and use the `Utf8String` string only when needed i.e. as little as possible. The rationale behind this is that there is some overhead associated with the usage of the `Utf8String` class.

The overhead is mostly in:

- constructors & assignment (where the input string is validated)
- iterator (where the bidirectional iterator moves to the next or the previous utf8 character)
- encoding & decoding

Of course, indexing by character (or byte) is possibly risky and broken and thus, not available in the class's interface.

As the user base of RTBkit expands, we are seeing more cases where utf8 would be needed and adding them everywhere is degrading performance to some extend. Ideally, we would like to use `std::string` everywhere and assume it could contain utf8. But, processing utf8 is currently much more costly (performance wise) and in many cases the strings are internal and will never contain utf8.

Deducing the encoding of the `std::string` from the context is generally a bad design as the type semantics is completely lost.

# Requirements

1. It should avoid mishandling utf8 string by error i.e. not deduce the encoding by the context
2. It should handle utf8 and ascii efficiently

# Proposal

The proposed solution is simple but adds a level of abstraction. Simply keep the `Utf8String` class that will detect and keep the encoding as part of its structure so that operations can be optimally selected based on the actual internal encoding.

It should also be used for every field that can possibly contain utf8 e.g. bid request fields and ad server event fields.

Use of `std::string` will be exclusively ascii by convention.

# Discussion

> Why not use utf8 everywhere and thus have only 1 concept for std::string. There is little measurable performance costs.

Maybe but there are still cases where assuming the utf8 encoding will degrade performances e.g. regular expression filters.

> Even if there is a performance cost, we're ready to take it to make the code simpler and easier to use.

Lots of work was (was, is and will be) put into RTBkit to make it fast and efficient. They sum up to many little things that do not look very costly individually but end up making a big difference. Since this has a direct impact on the cost of operation, great care should be taken not to take shortcuts.

# New Status

Since RTBKit is supposed to be a high performance software, we didn't want Unicode support to dramatically decrease performances. We then decided to make a little experiment to check if improving support for Unicode in RTBKt would have an impact or not.

## The new UnicodeString class

As said before, in RTBKit, we choosed to make our own Utf8String class rather than storing our unicode strngs in a plain std::string. That way, we can type-safely identify which strings are Unicode, and which strings are not supposed to contain any non-ascii characters (std::string). 
Now, the generic `UnicodeString` holds a generic Unicode string. The `UnicodeString` can either encode the string in UTF8 or UTF32. 

That being said, we decided to run an experiment with UTF8 to determine if replacing more and more strings in RTBKit by UnicodeString would have an impact or not. For the experiment, we collected two metrics:

* QPS
* auctionTotalTimeMs

Below are the results:

## Couple of UTF8 strings

This is the initial state of RTBKit where only a couple of strings where marked UTF8.

### QPS

**Without Filters**

![UTF8_1](images/requests_UTF8_2.png)
![UTF8_2](images/requests_UTF8_3.png)

Without filters, we can observe on theses graphics that the mean QPS is ~6250

**With Filters**

![UTF8_filter](images/requests_UTF8_filter.png)

With filters, the mean QPS is ~6200

### auctionTotalTimeMs

**Without Filters**

![auctionTotalTimeMs_1](images/auctionTotalTimeMs_upper98_UTF8_2.png)
![auctionTotalTimeMs_2](images/auctionTotalTimeMs_upper98_UTF8_3.png)

**With Filters**


![auctionTotalTimeMs_filter](images/auctionTotalTimeMs_upper98_UTF8_filter.png)

## UTF8 strings everywhere (except where ascii is guaranteed)

### QPS

**Without flters**

![UTF8_1_everywhere](images/requests_UTF8-everywhere.png)
![UTF8_2_everywhere](images/requests_UTF8-everywhere_2.png)

Despite the huge spike in the second graph, the mean QPS stays stable to ~6250

**With filters**

![UTF8_1_everywhere_filter](images/requests_UTF8-everywhere_filter.png)

### auctionTotalTimeMs

**Without Filters**

![auctionTotalTimeMs_1_everywhere](images/auctionTotalTimeMs_upper98_UTF8-everywhere.png)
![auctionTotalTimeMs_2_everywhere](images/auctionTotalTimeMs_upper98_UTF8-everywhere_2.png)

**With Filters**

![auctionTotalTimeMs_filter_everywhere](images/auctionTotalTimeMs_upper98_UTF8-everywhere_filter.png)

# Conclusions

By looking the two metrics, it is impossible to identify a clear difference between the two experiments (couple of unicode strings versus nearly all the strings in Unicode).
