#### A code snippet to get flags emojis from country code:

``` swift
func flag(country: String) -> String {
	let base: UInt32 = 127397
	var s = ""
	for v in country.unicodeScalars {
		s.unicodeScalars.append(unicodeScalars(base + v.value)!)
	}
	return String(s)
}
//and here's how to use it:
let s = flag(country: "DE") //🇩🇪

```
