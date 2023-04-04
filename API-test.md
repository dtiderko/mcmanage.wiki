# Send Hello

Print "Hello from client" on the application's console and receive a response text.

## URL

`GET /hello`

## Example Request

```rust
use log::info;
use reqwasm::http::Request;

fn main() {
    wasm_bindgen_futures::spawn_local(async move {
        let response = Request::get("http://127.0.0.1:8080/hello")
            .send()
            .await
            .unwrap()
            .text()
            .await
            .unwrap();
        info!("Got response: {response}");
    });
}
```

## Example Response

```text
Hello got send successfully.
```
