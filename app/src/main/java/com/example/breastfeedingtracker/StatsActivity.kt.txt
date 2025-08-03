package com.example.breastfeedingtracker

import android.os.Bundle
import android.widget.TextView
import androidx.appcompat.app.AppCompatActivity
import java.util.*

class StatsActivity : AppCompatActivity() {

    private lateinit var progressText: TextView
    private lateinit var progressBar: android.view.View
    private lateinit var sessionsList: TextView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_stats)

        progressText = findViewById(R.id.progressText)
        progressBar = findViewById(R.id.progressBar)
        sessionsList = findViewById(R.id.sessionsList)

        val sessions = intent.getParcelableArrayListExtra<Session>("sessions") ?: emptyList()

        showStats(sessions)
        showSessions(sessions)
    }

    private fun showStats(sessions: List<Session>) {
        val now = System.currentTimeMillis()
        val dayAgo = now - 24 * 3600 * 1000

        var sleepDuration = 0L
        for (s in sessions) {
            if (s.type == "sleep" && s.endTime > dayAgo) {
                sleepDuration += s.getDuration()
            }
        }

        val sleepHours = sleepDuration / 3600000
        val targetHours = 14L
        val progressWidth = (300 * (sleepHours.toFloat() / targetHours)).toInt().coerceAtMost(300)

        progressText.text = "Цель сна: ${targetHours}ч | Набрано: ${sleepHours}ч"
        progressBar.layoutParams.width = progressWidth
        progressBar.requestLayout()
    }

    private fun showSessions(sessions: List<Session>) {
        if (sessions.isEmpty()) {
            sessionsList.text = "Сессий пока нет."
            return
        }

        val builder = StringBuilder()
        for (s in sessions.reversed()) {
            builder.append("• ${s.getTypeLabel()}\n")
            builder.append("  ${s.getFormattedTime()} (${s.getFormattedDuration()})\n\n")
        }
        sessionsList.text = builder.toString()
    }
}