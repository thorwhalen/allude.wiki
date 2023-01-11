# kroki

@sylvainbonnot found this excellent resource: [kroki](https://kroki.io/)


## code codec

The [how section](https://kroki.io/#how) mentions how to encode code to be able to put it in the url to request for its interpretation. Below are the corresponding codecs to do this.

```python
import sys, base64, zlib
from functools import partial
from i2 import Pipe

encode = Pipe(
    str.encode,
    partial(zlib.compress, level=9),
    base64.urlsafe_b64encode,
    partial(bytes.decode, encoding='ascii')
)

decode = Pipe(
    base64.urlsafe_b64decode,
    zlib.decompress,
    partial(bytes.decode, encoding='utf8')
)

def test_code_codecs():
    x = 'digraph G {Hello->World}'

    encoded_x = encode(x)
    assert encoded_x == 'eNpLyUwvSizIUHBXqPZIzcnJ17ULzy_KSakFAGxACMY='

    decoded_x = decode(encoded_x)
    assert decoded_x == 'digraph G {Hello->World}'

```