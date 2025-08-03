package com.example.breastfeedingtracker

import android.os.Parcelable
import kotlinx.parcelize.Parcelize
import java.util.*

@Parcelize
data class Session(
    val type: String, // "left", "right", "sleep"
    val startTime: Long,
    val endTime: Long
) : Parcelable {

    fun getDuration(): Long = endTime - startTime

    fun getTypeLabel(): String = when (type) {
        "left" -> "Левая грудь"
        "right" -> "Правая грудь"
        "sleep" -> "Сон"
        else -> "Неизвестно"
    }

    fun getFormattedDuration(): String {
        val seconds = getDuration() / 1000
        val h = seconds / 3600
        val m = (seconds % 3600) / 60
        val s = seconds % 60
        return "%02d:%02d:%02d".format(h, m, s)
    }

    fun getFormattedTime(): String {
        val formatter = java.text.SimpleDateFormat("HH:mm", Locale.getDefault())
        val start = Date(startTime)
        val end = Date(endTime)
        return "${formatter.format(start)} → ${formatter.format(end)}"
    }
}