<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
<body class="container mt-5">
    <h2>Xabarlar jadvali</h2>
    <table class="table table-bordered mt-3">
        <thead class="table-dark">
            <tr>
                <th>№</th>
                <th>Ism</th>
                <th>Familiya</th>
                <th>Telefon raqam</th>
                <th>Email</th>
                <th>Yuborilgan xabar</th>
            </tr>
        </thead>
        <tbody>
            {% for x in xabarlar %}
            <tr>
                <td>{{ forloop.counter }}</td>
                <td>{{ x.ism }}</td>
                <td>{{ x.familiya }}</td>
                <td>{{ x.telefon }}</td>
                <td>{{ x.email }}</td>
                <td>{{ x.xabar_matni }}</td>
            </tr>
            {% endfor %}
        </tbody>
    </table>
</body>
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
<body class="container mt-5">
    <h2>Xabarlar jadvali</h2>
    <table class="table table-bordered mt-3">
        <thead class="table-dark">
            <tr>
                <th>№</th>
                <th>Ism</th>
                <th>Familiya</th>
                <th>Telefon raqam</th>
                <th>Email</th>
                <th>Yuborilgan xabar</th>
            </tr>
        </thead>
        <tbody>
            {% for x in xabarlar %}
            <tr>
                <td>{{ forloop.counter }}</td>
                <td>{{ x.ism }}</td>
                <td>{{ x.familiya }}</td>
                <td>{{ x.telefon }}</td>
                <td>{{ x.email }}</td>
                <td>{{ x.xabar_matni }}</td>
            </tr>
            {% endfor %}
        </tbody>
    </table>
</body>
