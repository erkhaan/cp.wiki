# competitive programming tricks, tips (c++)

## String input

Read whole line of string w/ whitespaces and etc:
```C++
string s; // {a, b, c}
getline(cin, s);
cout << s << endl; // {a, b, c}
```

Regular cin will read only one word before space:
```C++
string s; // {a, b, c}
cin >> s;
cout << s << endl; // {a,
```

## String sort
You can sort string like this:
```C++
string name = "Alice";
sort(name.begin(), name.end());
```

## Losing precision when using root
If limitations and solution allow it, its better to don't use root, because you may lose precision and its problematic for comparing similar values
```C++
    long double sum = xd * xd + yd * yd;
//    return pow(sum, half) ;
    return sum;
```