## What is Python UDF
User-defined Functions (UDFs) are a way to implement the user's custom logic into Texera. Texera supports rich Python UDF APIs that can achieve all kinds of purposes. In this guide, we will breakdown the UDF usage. 


***

<details>
<summary>

## UDF UI and Editor

</summary>

The UDF operator offers the following interface, requiring the user to provide the following inputs: `Python code`, `worker count`, and `output schema`.

<img width="551" alt="Screenshot 2023-07-04 at 12 51 37" src="https://github.com/Texera/texera/assets/17627829/ef57d6e5-9dbf-465f-bb57-3b48b8c33f32">

- Users can click on the "Edit code content" button to open the UDF code editor, where they can enter their custom Python code to define the desired operator.

- Users have the flexibility to adjust the parallelism of the UDF operator by modifying the number of workers. The engine will then create the corresponding number of workers to execute the same operator in parallel.

- Users need to provide the output schema of the UDF operator, which describes the output data's fields.
  - The option `Retain input columns` allows users to include the input schema as the foundation for the output schema.
  - The `Extra output column(s)` list allows users to define additional fields that should be included in the output schema.

- _Optionally_, users can click on the pencil icon located next to the operator name to make modifications to the name of the operator.
<img width="282" alt="Screenshot 2023-07-04 at 13 04 31" src="https://github.com/Texera/texera/assets/17627829/1294c45b-5e21-4b8d-9b45-7f3e3886ecd7">

</details>

***

<details>
<summary>

## Operator Definition

</summary>

### Iterator-based operator
In Texera, all operators are implemented as iterators, including Python UDFs.
Concepturally, a defined operator is executed as:

```python
operator = UDF() # initialize a UDF operator

... # some other initialization logics

# the main process loop
while input_stream.has_more():
    input_data = next_data()
    output_iterator = operator.process(input_data)
    for output_data in output_iterator:
        send(output_data)

... # some cleanup logics

```

</details>




