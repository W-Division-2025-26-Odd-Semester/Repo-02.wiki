<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Information Table</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
            margin: 0;
            padding: 0;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
        }
        th, td {
            padding: 12px;
            text-align: left;
            border: 1px solid #ddd;
        }
        th {
            background-color: #6a0dad; /* Purple background for column headers */
            color: white;
        }
        td {
            background-color: #e6e6fa; /* Light purple background for table cells */
        }
        tr:nth-child(even) td {
            background-color: #f2f2f2; /* Alternating row color */
        }
        tr:hover td {
            background-color: #d6a7f7; /* Hover effect */
        }
    </style>
</head>
<body>
    <h2 style="text-align:center;">Student Information Table</h2>
    <table>
        <thead>
            <tr>
                <th>Sl.No</th>
                <th>Name</th>
                <th>Roll No</th>
                <th>USN</th>
                <th>Phone No</th>
                <th>E-mail</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>1</td>
                <td>Vinayak Havinal</td>
                <td>2302</td>
                <td>01FE25BEE002</td>
                <td>8050452307</td>
                <td>01fe25bee002@kletech.ac.in</td>
            </tr>
            <tr>
                <td>2</td>
                <td>Rishith M</td>
                <td>2304</td>
                <td>01FE25BEE004</td>
                <td>9964445205</td>
                <td>01fe25bee002@kletech.ac.in</td>
            </tr>
            <tr>
                <td>3</td>
                <td>Radha H</td>
                <td>2341</td>
                <td>01FE25BEE042</td>
                <td>9110277918</td>
                <td>01fe25bee042@kletech.ac.in</td>
            </tr>
            <tr>
                <td>4</td>
                <td>Sandeep S</td>
                <td>2358</td>
                <td>01FE25BEE059</td>
                <td>7676813842</td>
                <td>01fe25bee059@kletech.ac.in</td>
            </tr>
                 <td>5</td>
                <td>Anagha M</td>
                <td>2306</td>
                <td>01FE25BEE007</td>
                <td>7019188070</td>
                <td>01fe25bee007@kletech.ac.in</td>
             </tr>
             </tr>
        </tbody>
    </table>
</body>
</html>