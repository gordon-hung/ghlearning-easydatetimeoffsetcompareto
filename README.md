# ghlearning-easydatetimeoffsetcompareto

**English** | [繁體中文](README.zh-TW.md)

## ▶ Run the sample

`src/Program.cs` is a single-file program that shows `DateTimeOffset.CompareTo` results for times in the same time zone and across time zones. It needs the [.NET 11 SDK](https://dotnet.microsoft.com/download), which can run a `.cs` file directly with `dotnet run`:

```bash
dotnet run src/Program.cs
```

---

## 📌 Why compare `DateTime` and `DateTimeOffset`?

Time handling is one of the most error-prone areas of .NET development, especially for:

* 🌍 Systems that span time zones
* 🔄 APIs and JSON serialisation
* 🧾 Storing times in a database
* ⏰ Token / session expiry checks
* 📡 Matching events in distributed systems

The two most common .NET time types are:

* `DateTime`
* `DateTimeOffset`

They look similar, but differ in a key way: **time-zone safety and whether a value identifies a unique instant**.

---

## 📌 DateTime vs DateTimeOffset

| Aspect | DateTime | DateTimeOffset |
| --- | --- | --- |
| Carries time-zone information | ❌ No | ✅ Includes the offset |
| Identifies a unique global instant | ❌ Not always (depends on `Kind`) | ✅ Always |
| Typical use | UI display, user input, schedule settings | DB timestamps, event logs, cross-time-zone systems |
| Serialisation safety | ❌ May lose time-zone information | ✅ Keeps the offset |
| Safe for comparisons | ⚠ May be off | ✅ Safe and reliable |
| Recommendation | Display only | ⭐ Prefer this |

---

## 📌 Why does `DateTime` cause problems?

`DateTime` has three `Kind` values:

```csharp
DateTimeKind.Utc
DateTimeKind.Local
DateTimeKind.Unspecified
```

### ⚠ Risks

When `DateTime` values with different kinds are compared:

* .NET compares the ticks without converting between kinds
* `Unspecified` may be treated as `Local` by later conversions
* Nothing throws
* The result can be silently wrong

This is a major source of time bugs in production systems.

---

## 📌 CompareTo vs comparison operators (`<`, `>`, `==`)

---

### ✅ CompareTo (recommended)

```csharp
int result = now.CompareTo(expiry);
```

| Return value | Meaning |
| --- | --- |
| `< 0` | Not yet expired |
| `= 0` | Expires exactly now |
| `> 0` | Expired |

### ✔ Advantages

* For `DateTimeOffset`, compares on the UTC instant
* Not affected by the offset of each value
* Works for sorting
* Reads clearly

---

### ⚠ Comparison operators (`<`, `>`, `==`)

```csharp
if (now > expiry)
{
    ...
}
```

#### Possible problems

* For `DateTime`, values of different kinds are compared without conversion
* `Unspecified` may be treated as `Local`
* Data coming from other systems is easy to get wrong

👉 Comparison operators are safe for `DateTimeOffset`, because a `DateTimeOffset` always converts to a unique UTC instant.

---

## 📌 Recommended code

---

### ✔ DateTimeOffset + CompareTo (best practice)

```csharp
var now = DateTimeOffset.UtcNow;
var expiry = new DateTimeOffset(2025, 1, 1, 0, 0, 0, TimeSpan.Zero);

if (now.CompareTo(expiry) > 0)
{
    Console.WriteLine("Expired");
}
else
{
    Console.WriteLine("Not expired");
}
```

---

### ✔ Comparison operators (safe with DateTimeOffset)

```csharp
if (now > expiry)
{
    Console.WriteLine("Expired");
}
```

---

### ❌ Not recommended (mixing DateTime kinds)

```csharp
var a = DateTime.Now;     // Local
var b = DateTime.UtcNow;  // UTC

Console.WriteLine(a > b);
```

👉 The result depends on the time zone of the machine it runs on.

---

## 📌 When should you use DateTimeOffset?

| Scenario | Recommendation |
| --- | --- |
| Database timestamps | ⭐ DateTimeOffset |
| Token / session expiry | ⭐ DateTimeOffset |
| Cross-time-zone systems | ⭐ DateTimeOffset |
| Distributed event systems | ⭐ DateTimeOffset |
| Displaying times in a UI | DateTime |
| Single-machine apps | DateTime |

---

## 📌 Best practices

### ⭐ Three rules for handling time

```
Store   → in UTC
Compare → with DateTimeOffset
Display → converted to the user's local time
```

---

### ⭐ Storing in the database

```csharp
DateTimeOffset.UtcNow
```

---

### ⭐ Converting for display

```csharp
expiry.ToLocalTime()
```

---

### ⭐ API format (ISO 8601)

```
2025-11-28T12:00:00+08:00
```

---

## 📌 Common mistakes

---

### ❌ Storing `DateTime.Now`

Can cause:

* Different results per deployment environment
* Time-zone errors
* Incorrect data comparisons

---

### ❌ Time strings without an offset

```
2025-11-28 12:00:00
```

👉 How this parses depends on the system's culture and time-zone settings.

---

### ❌ Using `DateTimeKind.Unspecified`

This is the most common and hardest-to-trace source of time bugs.

---

## 📌 Conclusion

### ✔ Almost every back-end system should prefer `DateTimeOffset`

### ✔ Use `DateTime` only for display or user input

---

## 📌 Further reading

* Abstracting time with `TimeProvider`
* Clock synchronisation in distributed systems
* Designing token and session lifetimes
* Time models in event sourcing

---

## For AI agents

See [AGENTS.md](AGENTS.md) for repository conventions and commands.
