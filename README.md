package com.example.loader;

import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    EditText username, key;
    Button loginBtn, updateBtn;
    TextView status;

    // fake data
    String validUser = "admin";
    String validKey = "12345";

    String currentVersion = "1.0";
    String latestVersion = "1.1";

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // connect XML
        username = findViewById(R.id.username);
        key = findViewById(R.id.key);
        loginBtn = findViewById(R.id.loginBtn);
        updateBtn = findViewById(R.id.updateBtn);
        status = findViewById(R.id.status);

        // login button
        loginBtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                String user = username.getText().toString();
                String userKey = key.getText().toString();

                if(user.equals(validUser) && userKey.equals(validKey)) {
                    status.setText("Login Success ✅");
                } else {
                    status.setText("Invalid Key ❌");
                }
            }
        });

        // update button
        updateBtn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {

                status.setText("Checking update...");

                // fake delay
                status.postDelayed(new Runnable() {
                    @Override
                    public void run() {

                        if(!currentVersion.equals(latestVersion)) {
                            status.setText("Update Available 🚀 Version: " + latestVersion);
                        } else {
                            status.setText("Already Updated ✔");
                        }

                    }
                }, 2000);
            }
        });
    }
}
