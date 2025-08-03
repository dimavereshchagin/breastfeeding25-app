package com.example.breastfeedingtracker

import android.content.Intent
import android.os.Bundle
import android.os.Handler
import android.os.Looper
import android.widget.*
import androidx.appcompat.app.AppCompatActivity
import java.util.*

class MainActivity : AppCompatActivity() {

    private lateinit var timerText: TextView
    private lateinit var leftBtn: Button
    private lateinit var rightBtn: Button
    private lateinit var sleepBtn: Button
    private lateinit var statsBtn: Button

    private var timerHandler = Handler(Looper.getMainLooper())
    private lateinit var timerRunnable: Runnable
    private var startTime: Long = 0
    private var isRunning = false
    private var currentAction = "" // "left", "right", "sleep"

    private val sessions = mutableListOf<Session>()
    private var lastBreast = "" // "", "left", "right"

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        bindViews()
        setupButtons()
        loadSessions()
        updateButtons()
        startTimerIfNeeded()
    }

    private fun bindViews() {
        timerText = findViewById(R.id.timerText)
        leftBtn = findViewById(R.id.leftBreastBtn)
        rightBtn = findViewById(R.id.rightBreastBtn)
        sleepBtn = findViewById(R.id.sleepBtn)
        statsBtn = findViewById(R.id.statsBtn)
    }

    private fun setupButtons() {
        leftBtn.setOnClickListener { startSession("left") }
        rightBtn.setOnClickListener { startSession("right") }
        sleepBtn.setOnClickListener { startSession("sleep") }
        timerText.setOnClickListener { stopSession() }
        statsBtn.setOnClickListener {
            val intent = Intent(this, StatsActivity::class.java)
            intent.putParcelableArrayListExtra("sessions", ArrayList(sessions))
            startActivity(intent)
        }
    }

    private fun startSession(type: String)