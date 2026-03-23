# Pytest

```python

def test_format_username_empty():
    assert format_username("MAX MUSTERMANN") == "Max Mustermann"
    with pytest.raises(ValueError, match="darf nicht leer sein"):
        format_username(" ")
```
